> 原文：[CPS Evaluator](https://lisperator.net/pltut/cps-evaluator/)

# CPS 求值器

**更新**：解释器、CPS 求值器和 CPS 编译器中都存在一个 bug：像 `a() && b()` 或 `a() || b()` 这样的表达式总是会求值两边。这当然是错误的，`b()` 是否被求值取决于 `a()` 的假值。修复很简单（将 `||` 和 `&&` 二元运算转换为 "if" 节点），但我还没有更新这些页面。惭愧。

我们的语言有两个问题：(1) 递归受 JS 栈限制，所以没有有效的方法进行迭代；(2) 它很慢。我们将在这里解决第一个问题，不幸的是代价是让它更慢。我们将以"延续传递风格"(CPS) 重写求值器。

## 什么是 CPS

你在 NodeJS 中一直都在用它。例如：

```javascript
fs.readFile("file.txt", "utf8", function CC(error, data){
  // 这个回调就是"延续"
  // readFile 不使用 `return` 返回值，
  // 而是用数据调用我们的回调。
});
```

在每一步，都有某个你需要调用的回调才能继续。延续传递风格使控制流"显式"——你不返回、不抛出、不 break 或 continue。没有任意跳转。你甚至不能对异步函数使用 for 或 while 循环。如果是这样，为什么语言中还有所有那些关键字？

手动用 CPS 编写程序不直观且容易出错，但我们必须这样重写求值器。

## evaluate 函数

CPS 求值器接收三个参数：表达式(AST)、环境和一个用结果调用的回调。以下是代码，我会像以前一样注释每种情况：

```javascript
function evaluate(exp, env, callback) {
  switch (exp.type) {
```

对于常量，我们只需返回其值。但记住，没有 return——而是用值调用回调。

```javascript
  case "num":
  case "str":
  case "bool":
    callback(exp.value);
    return;
```

"var" 也简单：从环境获取变量，传给回调。

```javascript
  case "var":
    callback(env.get(exp.value));
    return;
```

对于 "assign" 节点，我们需要先求值 "right" 表达式。为此我们调用 evaluate，传递一个接收结果（作为 right）的回调。然后我们用设置变量的结果调用原始回调（实际上就是值）。

```javascript
  case "assign":
    if (exp.left.type != "var")
      throw new Error("Cannot assign to " + JSON.stringify(exp.left));
    evaluate(exp.right, env, function(right){
      callback(env.set(exp.left.value, right));
    });
    return;
```

类似地，对于 "binary" 节点，我们需要先求值 "left" 节点，然后是 "right" 节点，然后用应用运算符的结果调用回调。和以前一样，我们递归调用 evaluate 并传递继续下一步的回调。

```javascript
  case "binary":
    evaluate(exp.left, env, function(left){
      evaluate(exp.right, env, function(right){
        callback(apply_op(exp.operator, left, right));
      });
    });
    return;
```

"let" 看起来有点复杂，但很简单。我们有一些变量定义。它们的 "def"（初始值）可能缺失，此时默认为 false；但当值存在时，我们需要递归调用 evaluate 来计算它。

如果你在 NodeJS 中工作过，可能已经多次解决类似问题。因为回调，我们不能使用简单的 for，所以需要逐个计算这些表达式（想象 evaluate 函数可能不会立即返回，而是异步的）。下面的 loop 函数（立即调用）接收一个环境和当前要计算的定义索引。

- 如果索引等于 vars.length，表示完成，环境有所有定义，因此 `evaluate(exp.body, env, callback)`。注意这次我们不自己调用回调，而是把它传给 evaluate 作为运行 exp.body 后要做的事。

- 如果索引较小，求值当前定义并传递一个回调，在用刚计算的值扩展环境后 `loop(scope, i + 1)`。

```javascript
  case "let":
    (function loop(env, i){
      if (i < exp.vars.length) {
        var v = exp.vars[i];
        if (v.def) evaluate(v.def, env, function(value){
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
```

我们将在单独的函数中处理 "lambda"，稍后描述。

```javascript
  case "lambda":
    callback(make_lambda(env, exp));
    return;
```

执行 "if"，我们求值条件。如果不是 false，求值 "then" 分支，否则求值 "else" 分支（如果存在），否则传 false 给回调。同样注意 "then"/"else" 不需要自己运行回调，只需把它传给 evaluate 作为计算那些表达式后的"下一件事"。

```javascript
  case "if":
    evaluate(exp.cond, env, function(cond){
      if (cond !== false) evaluate(exp.then, env, callback);
      else if (exp.else) evaluate(exp.else, env, callback);
      else callback(false);
    });
    return;
```

"prog" 节点处理方式与 "let" 类似，但更简单，因为不需要扩展作用域和定义变量。同样的通用模式：我们有处理第 i 个表达式的 loop 函数。当 i 等于 prog.length 时完成，返回最后一个表达式的值（当然"返回"意味着用值调用回调）。注意我们通过将最后一个值作为 loop 的参数传递来跟踪它（初始为 false，以防 prog 主体为空）。

```javascript
  case "prog":
    (function loop(last, i){
      if (i < exp.prog.length) evaluate(exp.prog[i], env, function(val){
        loop(val, i + 1);
      }); else {
        callback(last);
      }
    })(false, 0);
    return;
```

对于 "call" 节点，我们需要先求值 "func"，然后按顺序求值参数。同样，loop 函数类似地处理它们，只是这次它构建一个结果数组。该数组第一个值必须是回调，因为 make_lambda 返回的闭包也将是延续传递风格，所以不使用 return 而是用结果调用回调。

```javascript
  case "call":
    evaluate(exp.func, env, function(func){
      (function loop(args, i){
        if (i < exp.args.length) evaluate(exp.args[i], env, function(arg){
          args[i + 1] = arg;
          loop(args, i + 1);
        }); else {
          func.apply(null, args);
        }
      })([ callback ], 0);
    });
    return;
```

与以前相同的结尾。如果不知道怎么做，抛出错误。

```javascript
  default:
    throw new Error("I don't know how to evaluate " + exp.type);
  }
}
```

你可以注意到上面的每种情况都以 `return` 结束。没有返回值；结果总是传给回调。如果有什么的话，我们希望执行永远不要回到 case；但这就是 JS 的工作方式。我们需要那些 return 语句以免落入下一个 case。

### 新的 make_lambda

在这个版本中，所有函数将接收第一个参数"延续"——一个用结果调用的回调。其后是运行时传入的其他参数，但这个总是由求值器插入。以下是新的 make_lambda 代码：

```javascript
function make_lambda(env, exp) {
  if (exp.name) {
    env = env.extend();
    env.def(exp.name, lambda);
  }
  function lambda(callback) {
    var names = exp.vars;
    var scope = env.extend();
    for (var i = 0; i < names.length; ++i)
      scope.def(names[i],
                i + 1 < arguments.length
                ? arguments[i + 1]
                : false);
    evaluate(exp.body, scope, callback);
  }
  return lambda;
}
```

只是稍作修改。它用新的变量绑定扩展作用域（参数）。它必须考虑到那个"callback"参数是第一个（因此在 arguments 中用 i + 1）。最后它用 evaluate 在新作用域中运行函数体，像以前一样，但把回调传给求值器而不是返回结果。

顺便说一下，注意这是唯一使用迭代循环（for）的地方。因为参数在求值 "call" 节点时已经计算好——不需要为它们调用求值器并传递回调来获取每个参数的值。

## 原语

对于 CPS 求值器，原语函数将接收回调作为第一个参数。我们在定义原语时必须记住这一点。以下是新版本的一些简单测试代码：

```javascript
var code = "sum = lambda(x, y) x + y; print(sum(2, 3));";
var ast = parse(TokenStream(InputStream(code)));
var globalEnv = new Environment();

// 定义 "print" 原语函数
globalEnv.def("print", function(callback, txt){
  console.log(txt);
  callback(false); // 用某个返回值调用延续
  // 如果不调用，程序会在 print 后突然停止！
});

// 运行求值器
evaluate(ast, globalEnv, function(result){
  // 整个程序的结果现在在 "result" 中
});
```

## 小测试

再玩一下 fib：

但如果增加到 fib(27)，我们会得到"stack overflow"错误。实际上栈现在增长快得多，所以这个求值器只能计算到 fib(12)（至少在我的浏览器中……你的可能不同）。令人失望，但在[下一页](./12-stack-guard.md)我会展示如何绕过它。
