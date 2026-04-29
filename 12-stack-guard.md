> 原文：[Guarding the stack](https://lisperator.net/pltut/cps-evaluator/stack-guard)

# 保护栈

在 CPS 求值器中，栈耗尽得更快，因为求值器不断调用其他函数，从不返回。不要被 return 语句欺骗——它们是必要的，但在非常深的递归情况下它们永远不会被到达，因为我们得到栈溢出错误。

让我们想象一个非常简单程序的栈是什么样子。我展示伪代码，不包括 env，因为它对这个观点不重要：

```lisp
print(1 + 2 * 3);
```

```
## stack:
evaluate( print(1 + 2 * 3), K0 )
  evaluate( print, K1 )
  K1(print)               # 它是个 var，从环境获取
  evaluate( 1 + 2 * 3, K2 )
    evaluate( 2 * 3, K3 )
      evaluate( 2, K4 )
      K4(2)               # 2 是常量，用值调用延续
      evaluate( 3, K5 )   # 3 也是，但我们仍在嵌套
      K5(3)
    K3(6)                 # 2*3 的结果
    evaluate( 1, K6 )     # 同样，常量
    K6(1)
  K2(7)                   # 1+2*3 的结果
  print(K0, 7)            # 终于可以调用 print
  K0(false)               # 原始延续。print 返回 false。
```

只有在最后一个延续（K0）运行后，一长串无意义的 return 才会回绕栈。如果我们甚至对如此简单的程序都嵌套这么多，很容易想象 fib(13) 如何耗尽栈空间。

## 栈保护器

按照我们写的新求值器，栈简直成了垃圾。每步之后需要进行的所有计算都封装在回调中，作为参数传递。这引发了一个问题：

如果 JavaScript 提供某种方式重置栈会怎样？那我们可以不时这样做，像某种垃圾回收，深度递归就能工作。

假设我们有一个 GUARD 函数可以做到。它接收两个值：要调用的函数和传递给它的参数数组。它检查栈是否嵌套太深，如果是，重置栈并在之后调用该函数。否则什么都不做。

使用这个函数，我们重写求值器如下。我不会注释每种情况，因为它和以前代码一样；唯一的增加是在做任何其他事之前对每个函数进行 GUARD。

```javascript
function evaluate(exp, env, callback) {
  GUARD(evaluate, arguments);
  switch (exp.type) {
  case "num":
  case "str":
  case "bool":
    callback(exp.value);
    return;

  case "var":
    callback(env.get(exp.value));
    return;

  case "assign":
    if (exp.left.type != "var")
      throw new Error("Cannot assign to " + JSON.stringify(exp.left));
    evaluate(exp.right, env, function CC(right){
      GUARD(CC, arguments);
      callback(env.set(exp.left.value, right));
    });
    return;

  case "binary":
    evaluate(exp.left, env, function CC(left){
      GUARD(CC, arguments);
      evaluate(exp.right, env, function CC(right){
        GUARD(CC, arguments);
        callback(apply_op(exp.operator, left, right));
      });
    });
    return;

  case "let":
    (function loop(env, i){
      GUARD(loop, arguments);
      if (i < exp.vars.length) {
        var v = exp.vars[i];
        if (v.def) evaluate(v.def, env, function CC(value){
          GUARD(CC, arguments);
          var scope = env.extend();
          scope.def(v.name, value);
          loop(scope, i + 1);
        }); else {
          var scope = env.extend();
          scope.def(v.name, false);
          loop(scope, i + 1);
        }
      } else {
        evaluate(exp.body, env, callback);
      }
    })(env, 0);
    return;

  case "lambda":
    callback(make_lambda(env, exp));
    return;

  case "if":
    evaluate(exp.cond, env, function CC(cond){
      GUARD(CC, arguments);
      if (cond !== false) evaluate(exp.then, env, callback);
      else if (exp.else) evaluate(exp.else, env, callback);
      else callback(false);
    });
    return;

  case "prog":
    (function loop(last, i){
      GUARD(loop, arguments);
      if (i < exp.prog.length) evaluate(exp.prog[i], env, function CC(val){
        GUARD(CC, arguments);
        loop(val, i + 1);
      }); else {
        callback(last);
      }
    })(false, 0);
    return;

  case "call":
    evaluate(exp.func, env, function CC(func){
      GUARD(CC, arguments);
      (function loop(args, i){
        GUARD(loop, arguments);
        if (i < exp.args.length) evaluate(exp.args[i], env, function CC(arg){
          GUARD(CC, arguments);
          args[i + 1] = arg;
          loop(args, i + 1);
        }); else {
          func.apply(null, args);
        }
      })([ callback ], 0);
    });
    return;

  default:
    throw new Error("I don't know how to evaluate " + exp.type);
  }
}
```

对于匿名函数，我必须声明一个名称才能引用它们。我用了 CC（代表"当前延续"）。替代方案是 arguments.callee 但我们不要用废弃的 API。

make_lambda 也有类似的一行改动：

```javascript
function make_lambda(env, exp) {
  if (exp.name) {
    env = env.extend();
    env.def(exp.name, lambda);
  }
  function lambda(callback) {
    GUARD(lambda, arguments); // <-- 这里
    var names = exp.vars;
    var scope = env.extend();
    for (var i = 0; i < names.length; ++i)
      scope.def(names[i], i + 1 < arguments.length ? arguments[i + 1] : false);
    evaluate(exp.body, scope, callback);
  }
  return lambda;
}
```

GUARD 的实现非常简单。如何从深度嵌套的调用中突然退出？——使用异常。所以我们维护一个全局变量作为栈嵌套限制，当它太深时，抛出。我们抛出一个 Continuation 对象，保存计算的未来——要调用的函数及其参数：

```javascript
var STACKLEN;
function GUARD(f, args) {
  if (--STACKLEN < 0) throw new Continuation(f, args);
}
function Continuation(f, args) {
  this.f = f;
  this.args = args;
}
```

最后，我们需要设置一个循环来捕获 Continuation 对象。我们需要通过该循环运行求值器才能使整个技巧工作。

```javascript
function Execute(f, args) {
  while (true) try {
    STACKLEN = 200;
    return f.apply(null, args);
  } catch(ex) {
    if (ex instanceof Continuation)
      f = ex.f, args = ex.args;
    else throw ex;
  }
}
```

Execute 接收要运行的函数和传递的参数。它在循环中执行，但注意 return——如果函数运行没有炸栈，我们就在那里停止。每次恢复循环时 STACKLEN 被初始化。我发现 200 是个好值。当捕获 Continuation 时，恢复新的函数和参数并继续循环。此时栈被异常清除了，所以我们可以再次嵌套。

现在用 Execute 运行求值器，我们这样做：

```javascript
Execute(evaluate, [ ast, globalEnv, function(result){
  console.log("*** Result:", result);
}]);
```

## 测试

我们的 fib 函数不再失败：

不幸的是，如果尝试 fib(27)，执行时间大约比第一个（非 CPS）版本慢 4 倍。但至少我们有无限递归，例如：

我们的语言确实比 JavaScript 慢得多！想象一下每次变量查找都要经过我们的 Environment 对象。尝试优化解释器是徒劳的——我们走不了多远。更快速度的解决方案是将 λ 语言编译为原生 JS，这正是我们要做的。但先让我们看看[CPS 求值器的一些有趣后果](./13-continuations.md)。
