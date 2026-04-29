> 原文：[Adding new constructs](https://lisperator.net/pltut/eval1/new-constructs)

# 添加新语法结构

我们的语言有点太简陋了。例如，没有办法引入新变量。如我所说，我们需要使用 IIFE，所以看起来像这样（愚蠢的例子，想不出更好的）：

```lisp
(λ(x, y){
  (λ(z){ ## 当一个变量依赖另一个时变得更糟
    print(x + y + z);
  })(x + y);
})(2, 3);
```

我们想添加一个 `let` 关键字，让我们可以这样写：

```lisp
let (x = 2, y = 3, z = x + y) print(x + y + z);
```

对于每个定义，之前定义的变量变得可用。那个 `let` 可以这样翻译：

```lisp
(λ(x){
  (λ(y){
    (λ(z){
      print(x + y + z);
    })(x + y);
  })(3);
})(2);
```

这种转换可以直接由解析器处理，不需要修改求值器。我们可以不添加专用的 "let" 节点，而将整个东西转换为 "call" 和 "lambda" 节点。这意味着我们没有给语言添加任何语义能力——这被称为"语法糖"，将其转换为已知 AST 节点的操作称为"脱糖"(desugaring)。

然而，既然我们反正要修改解析器，让我们添加专用的 "let" 节点，因为它可以更高效地求值（不需要创建闭包并立即调用它们；我们只需要扩展作用域）。

我们还将支持 Scheme 流行的"命名 let"语法。它允许我们更容易地定义循环表达式：

```lisp
print(let loop (n = 10)
  if n > 0 then n + loop(n - 1)
  else 0);
```

这是一个计算 10 + 9 + ... + 0 和的递归循环。在目前语言中我们需要这样写：

```lisp
print((λ(loop){
  loop = λ(n) if n > 0 then n + loop(n - 1)
               else 0;
  loop(10);
})());
```

为了更简单，我们将添加"命名函数"概念。所以我们也能这样写：

```lisp
print((λ loop (n) if n > 0 then n + loop(n - 1)
                  else 0)
      (10));
```

总结一下，我们需要做的修改：

- 支持 lambda 关键字后可选的名称。如果存在，函数运行的环境必须定义该名称指向函数本身。这完全像 JavaScript 中的命名函数表达式。

- 支持新的 `let` 关键字。其后有一个可选名称和一个括号括起的列表（可能为空），形式为 `foo = EXPRESSION`，用逗号分隔。`let` 的主体是单个表达式（显然可以是 `{group}`）。

## 解析器修改

首先，[词法分析器](./04-token-stream.md)的一个很小修改，我们需要将 `let` 添加到关键字列表：

```javascript
var keywords = " let if then else lambda λ true false ";
```

我们需要修改解析器中的 `parse_lambda` 以考虑可选的函数名：

```javascript
function parse_lambda() {
  return {
    type: "lambda",
    name: input.peek().type == "var" ? input.next().value : null, // 这行
    vars: delimited("(", ")", ",", parse_varname),
    body: parse_expression()
  };
}
```

现在定义 `let` 解析器：

```javascript
function parse_let() {
  skip_kw("let");
  if (input.peek().type == "var") {
    var name = input.next().value;
    var defs = delimited("(", ")", ",", parse_vardef);
    return {
      type: "call",
      func: {
        type: "lambda",
        name: name,
        vars: defs.map(function(def){ return def.name }),
        body: parse_expression(),
      },
      args: defs.map(function(def){ return def.def || FALSE })
    };
  }
  return {
    type: "let",
    vars: delimited("(", ")", ",", parse_vardef),
    body: parse_expression(),
  };
}
```

它处理两种情况。如果 `let` 后有一个 "var" token，则是命名 let。我们用 `delimited` 读取定义，因为它们在括号内并用逗号分隔，使用下面定义的 `parse_vardef` 辅助函数。然后返回一个 "call" 节点，调用命名函数表达式（所以整个结果节点是 IIFE）。函数的参数名是 let 中定义的变量，"call" 会负责在 `args` 中发送值。函数体当然通过 `parse_expression()` 获取。

如果不是命名 let，我们返回一个 "let" 节点，包含 `vars` 和 `body`。`vars` 包含 `{ name: VARIABLE, def: AST }`，由以下函数从 let 定义列表解析：

```javascript
function parse_vardef() {
  var name = parse_varname(), def;
  if (is_op("=")) {
    input.next();
    def = parse_expression();
  }
  return { name: name, def: def };
}
```

我们还需要在分发器 (`parse_atom`) 中考虑遇到 `let` 关键字的可能性，所以添加这行：

```javascript
// 可以在处理 parse_if 之前
if (is_kw("let")) return parse_let();
```

## 求值器修改

由于我们选择修改 AST 而不是脱糖为已知 AST 节点，我们必须更新求值器以考虑这些变化。

为了支持可选的函数名，`make_lambda` 函数变为：

```javascript
function make_lambda(env, exp) {
  if (exp.name) { // 这些
    env = env.extend(); // 行
    env.def(exp.name, lambda); // 是
  } // 新的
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

如果函数名存在，我们在闭包创建时立即扩展作用域并定义名称指向新创建的闭包。其余不变。

最后，处理 "let" AST，在求值器中添加以下情况：

```javascript
case "let":
  exp.vars.forEach(function(v){
    var scope = env.extend();
    scope.def(v.name, v.def ? evaluate(v.def, env) : false);
    env = scope;
  });
  return evaluate(exp.body, env);
```

注意它为每个变量扩展作用域，如果有初始化代码则通过求值定义变量。然后只需求值 let 主体。

## 结论

进行这些修改并不难，因为整个语言是我们自己写的。但如果是别人写的呢？我们没有源代码；更重要的是，如果它是每个人都安装的标准语言呢？它期望程序符合某种（僵化的）语法？那个语言就是 JavaScript。想象你想给 JavaScript 添加新的语法结构——你能吗？不可能，即使你可以向维护 JS 的大人物提议，也需要好几年你的提议才能被考虑、接受、标准化和广泛实现。在 JavaScript 中，我们是囚犯（除非我们在其之上实现自己的语言）。

我告诉过你我会论证为什么 Lisp 是一门伟大的语言：在 Lisp 中，我们可以添加语法结构而无需修改解析器/求值器/编译器的实际实现，从而使我们的生命更轻松，而不把这些结构强加给所有语言用户，当然也不需要等待好几年让某个委员会批准我们的想法并让其他人实现它。Lisp 就是自由。如果 Lisp 没有命名函数或 let 结构，我们可以用比上面更少的代码添加它们，而且它们看起来感觉就像内置结构。
