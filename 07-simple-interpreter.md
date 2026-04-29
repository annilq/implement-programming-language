> 原文：[Simple interpreter](https://lisperator.net/pltut/eval1/)

# 简单解释器

**更新**：解释器、CPS 求值器和 CPS 编译器中都存在一个 bug：像 `a() && b()` 或 `a() || b()` 这样的表达式总是会求值两边。这当然是错误的，`b()` 是否被求值取决于 `a()` 的假值。修复很简单（将 `||` 和 `&&` 二元运算转换为 "if" 节点），但我还没有更新这些页面。惭愧。

回顾一下：到目前为止我们写了 3 个函数：`InputStream`、`TokenStream` 和 `parse`。要从代码获取 AST，现在我们可以这样做：

```javascript
var ast = parse(TokenStream(InputStream(code)));
```

编写解释器比解析器容易。我们只需遍历 AST，按正常顺序执行表达式。

## 环境

正确执行的关键是正确维护环境——一个保存变量绑定的结构。它将作为参数传递给我们的 `evaluate` 函数。每次进入 "lambda" 节点时，我们必须用新变量（函数参数）扩展环境，并在运行时用传入的值初始化它们。如果参数遮蔽了外部作用域的变量（这里我将互换单词 scope 和 environment），我们必须在离开函数时小心恢复之前的值。

实现这一点的最简单方法是使用 JavaScript 的原型继承。进入函数时，我们创建一个新环境，将其原型设为外部（父）环境，并在新环境中求值函数体。这样退出时我们不需要做任何事——外部环境已经包含任何被遮蔽的绑定。

下面是 Environment 对象的定义：

```javascript
function Environment(parent) {
  this.vars = Object.create(parent ? parent.vars : null);
  this.parent = parent;
}
Environment.prototype = {
  extend: function() {
    return new Environment(this);
  },
  lookup: function(name) {
    var scope = this;
    while (scope) {
      if (Object.prototype.hasOwnProperty.call(scope.vars, name))
        return scope;
      scope = scope.parent;
    }
  },
  get: function(name) {
    if (name in this.vars)
      return this.vars[name];
    throw new Error("Undefined variable " + name);
  },
  set: function(name, value) {
    var scope = this.lookup(name);
    // 不允许从嵌套环境定义全局变量
    if (!scope && this.parent)
      throw new Error("Undefined variable " + name);
    return (scope || this).vars[name] = value;
  },
  def: function(name, value) {
    return this.vars[name] = value;
  }
};
```

Environment 对象有一个 parent，指向父作用域。全局作用域的 parent 为 null。它还有一个 vars 属性，保存变量绑定。对于顶层（全局）作用域，它初始化为 `Object.create(null)`；对于子作用域，初始化为 `Object.create(parent.vars)`，以便通过原型继承"看到"当前绑定。

有以下方法：

- `extend()` — 创建子作用域。
- `lookup(name)` — 查找定义给定名称变量的作用域。
- `get(name)` — 获取变量的当前值。如果变量未定义则抛出错误。
- `set(name, value)` — 设置变量的值。需要查找定义该变量的实际作用域。如果未找到且我们不在全局作用域，则抛出错误。
- `def(name, value)` — 在当前作用域创建（或遮蔽、或覆盖）变量。

## evaluate 函数

有了 Environment，我们可以进入主要问题了。这个函数将是一个大型 switch 语句，按节点类型分发，包含求值每种节点的逻辑。我会在每种情况下注释：

```javascript
function evaluate(exp, env) {
  switch (exp.type) {
```

对于常量节点，我们直接返回其值：

```javascript
  case "num":
  case "str":
  case "bool":
    return exp.value;
```

变量从环境中获取。记住 "var" token 的名称在 value 属性中：

```javascript
  case "var":
    return env.get(exp.value);
```

对于赋值，我们需要检查左侧是否是 "var" token（如果不是，抛出错误；目前我们不支持对其他东西赋值）。然后用 `env.set` 设置值。注意需要先通过递归调用 `evaluate` 计算值。

```javascript
  case "assign":
    if (exp.left.type != "var")
      throw new Error("Cannot assign to " + JSON.stringify(exp.left));
    return env.set(exp.left.value, evaluate(exp.right, env));
```

"binary" 节点需要对两个操作数应用运算符。我们稍后写 `apply_op` 函数，它很简单。同样需要递归调用求值器来计算左右操作数：

```javascript
  case "binary":
    return apply_op(exp.operator,
                    evaluate(exp.left, env),
                    evaluate(exp.right, env));
```

"lambda" 节点实际上会产生一个 JavaScript 闭包，所以它可以像普通函数一样从 JavaScript 调用。我写了一个 `make_lambda` 函数，稍后定义：

```javascript
  case "lambda":
    return make_lambda(env, exp);
```

求值 "if" 节点很简单：先求值条件。如果不是 false，则求值 "then" 分支并返回其值。否则，求值 "else" 分支（如果存在），或返回 false。

```javascript
  case "if":
    var cond = evaluate(exp.cond, env);
    if (cond !== false) return evaluate(exp.then, env);
    return exp.else ? evaluate(exp.else, env) : false;
```

"prog" 是表达式序列。我们按顺序求值并返回最后一个的值。对于空序列，返回值初始化为 false。

```javascript
  case "prog":
    var val = false;
    exp.prog.forEach(function(exp){ val = evaluate(exp, env) });
    return val;
```

对于 "call" 节点，我们需要调用函数。先求值 func，它应该返回一个普通 JS 函数，然后求值 args 并应用该函数。

```javascript
  case "call":
    var func = evaluate(exp.func, env);
    return func.apply(null, exp.args.map(function(arg){
      return evaluate(arg, env);
    }));
```

我们永远不应该到这里，但以防我们在解析器中添加新节点类型却忘记更新求值器，让我们抛出一个清晰的错误。

```javascript
  default:
    throw new Error("I don't know how to evaluate " + exp.type);
  }
}
```

这是求值器的核心，如你所见它非常简单。我们还需要写两个函数，让我们从最简单的 `apply_op` 开始：

```javascript
function apply_op(op, a, b) {
  function num(x) {
    if (typeof x != "number")
      throw new Error("Expected number but got " + x);
    return x;
  }
  function div(x) {
    if (num(x) == 0)
      throw new Error("Divide by zero");
    return x;
  }
  switch (op) {
    case "+"  : return num(a) + num(b);
    case "-"  : return num(a) - num(b);
    case "*"  : return num(a) * num(b);
    case "/"  : return num(a) / div(b);
    case "%"  : return num(a) % div(b);
    case "&&" : return a !== false && b;
    case "||" : return a !== false ? a : b;
    case "<"  : return num(a) < num(b);
    case ">"  : return num(a) > num(b);
    case "<=" : return num(a) <= num(b);
    case ">=" : return num(a) >= num(b);
    case "==" : return a === b;
    case "!=" : return a !== b;
  }
  throw new Error("Can't apply operator " + op);
}
```

它接收运算符和参数。只是一个无聊的 switch 来应用它。与 JavaScript 对任何参数应用任何运算符并不管是否有意义不同，我们要求数字运算符的操作数必须是数字，除数不能为零，使用小辅助函数 `num` 和 `div`。对于字符串我们会定义别的。

## make_lambda

`make_lambda` 有点微妙：

```javascript
function make_lambda(env, exp) {
  function lambda() {
    var names = exp.vars;
    var scope = env.extend();
    for (var i = 0; i < names.length; ++i)
      scope.def(names[i], i < arguments.length ? arguments[i] : false);
    return evaluate(exp.body, scope);
  }
  return lambda;
}
```

如你所见，它返回一个普通 JavaScript 函数，闭包了环境和要求值的表达式。理解这一点很重要：创建这个闭包时什么都没发生——但当它被调用时，它会扩展创建时保存的环境，加入参数/值的新绑定（如果传入的值少于函数的参数列表，缺失的参数会得到值 false）。然后在新作用域中求值函数体。

## 原语函数

你可以观察到我们的语言没有提供任何与外部世界交互的方式。在某些代码示例中我使用了 `print` 和 `println` 函数，但它们没有在任何地方定义。这些必须作为原语函数定义（即，我们用 JavaScript 编写它们并插入到全局环境中）。

现在把所有东西放在一起，这是一个测试程序：

```javascript
// 一些测试代码
var code = "sum = lambda(x, y) x + y; print(sum(2, 3));";

// 记住，parse 接收 TokenStream，TokenStream 接收 InputStream
var ast = parse(TokenStream(InputStream(code)));

// 创建全局环境
var globalEnv = new Environment();

// 定义 "print" 原语函数
globalEnv.def("print", function(txt){
  console.log(txt);
});

// 运行求值器
evaluate(ast, globalEnv); // 将打印 5
```

## 下载

你可以[下载我们目前写的代码](https://lisperator.net/s/lambda/lambda-eval1.js~54f12bda58cf47a12908a271247e75de2ab086d8)。它可以用 NodeJS 运行——只需将代码通过标准输入传递给求值，例如：

```bash
echo 'sum = lambda(x, y) x + y; println(sum(2, 3));' | node lambda-eval1.js
```

下一节我们将[稍微玩一下我们的 λ 语言](./08-play.md)。
