> 原文：[The parser](https://lisperator.net/pltut/parser/the-parser)

# 解析器实现

解析器创建 [AST 章节](./05-the-ast.md)中描述的 AST 节点。

得益于词法分析器的工作，解析器操作于 token 流而不是处理单个字符。它仍然定义了许多辅助函数来降低复杂度。这里我将讨论构成解析器的主要函数。让我们从一个高层次的函数开始——lambda 解析器：

```javascript
function parse_lambda() {
  return {
    type: "lambda",
    vars: delimited("(", ")", ",", parse_varname),
    body: parse_expression()
  };
}
```

这个函数在 lambda 关键字已经被看到并从输入中"吃掉"后才会被调用，所以它只需要解析参数名；参数名在括号内并用逗号分隔。比起把这些代码放在 `parse_lambda` 中，我更倾向于编写一个 `delimited` 函数，它接受这些参数：起始 token、结束 token、分隔符，以及一个解析起始/结束 token 之间内容的函数。在这种情况下，它是 `parse_varname`，它会在遇到任何不像变量的东西时抛出错误。函数体是一个表达式，所以我们用 `parse_expression` 获取它。

`delimited` 是更低一层的函数：

```javascript
function delimited(start, stop, separator, parser) {
  var a = [], first = true;
  skip_punc(start);
  while (!input.eof()) {
    if (is_punc(stop)) break;
    if (first) first = false; else skip_punc(separator);
    if (is_punc(stop)) break; // 最后的分隔符可以省略
    a.push(parser());
  }
  skip_punc(stop);
  return a;
}
```

如你所见，它使用了更多工具：`is_punc` 和 `skip_punc`。前者会在当前 token 是给定的标点符号时返回 true（不"吃掉"它），而 `skip_punc` 会确保当前 token 是该标点符号（否则抛出错误）并从输入中丢弃它。

解析整个程序的函数可能是最简单的：

```javascript
function parse_toplevel() {
  var prog = [];
  while (!input.eof()) {
    prog.push(parse_expression());
    if (!input.eof()) skip_punc(";");
  }
  return { type: "prog", prog: prog };
}
```

因为没有语句，我们只需调用 `parse_expression()` 读取表达式，直到到达输入末尾。使用 `skip_punc(";")` 我们要求在这些表达式之间使用分号。

另一个简单的例子：`parse_if()`：

```javascript
function parse_if() {
  skip_kw("if");
  var cond = parse_expression();
  if (!is_punc("{")) skip_kw("then");
  var then = parse_expression();
  var ret = { type: "if", cond: cond, then: then };
  if (is_kw("else")) {
    input.next();
    ret.else = parse_expression();
  }
  return ret;
}
```

它用 `skip_kw` 跳过 if 关键字（如果当前 token 不是给定的关键字，则抛出错误），用 `parse_expression()` 读取条件。接下来，如果后续分支不以 `{` 开头，我们要求关键字 `then` 存在（我觉得没有它语法太稀疏）。分支只是表达式，所以我们也用 `parse_expression()` 处理它们。`else` 分支是可选的，所以在解析前需要检查关键字是否存在。

拥有许多小工具对于保持代码简单非常有帮助。我们几乎像拥有专门用于解析的高级语言一样编写解析器。所有这些函数都是"相互递归"的，例如：有一个 `parse_atom()` 函数是主要的分发器——根据当前 token 调用其他函数。其中一个是 `parse_if()`（当当前 token 是 `if` 时调用），而那又会调用 `parse_expression()`。但 `parse_expression()` 又调用 `parse_atom()`。不会出现无限循环的原因是在每一步，某个函数或其他函数至少会前进一个 token。

这种解析器被称为"[递归下降解析器](http://en.wikipedia.org/wiki/Recursive_descent_parser)"，它可能是最容易手工编写的解析器类型。

## 更底层：parse_atom() 和 parse_expression()

`parse_atom()` 根据当前 token 进行主要的分发工作：

```javascript
function parse_atom() {
  return maybe_call(function(){
    if (is_punc("(")) {
      input.next();
      var exp = parse_expression();
      skip_punc(")");
      return exp;
    }

    // 这是实现一元运算符的正确位置。
    // 以下是布尔否定的代码，存在于 lambda.js 的最终版本中，
    // 但我在这里把它留出来了，因为本教程中的解释器和编译器
    // 没有实现对它的支持：
    //
    // if (is_op("!")) {
    //   input.next();
    //   return {
    //     type: "not",
    //     body: parse_atom()
    //   };
    // }

    if (is_punc("{")) return parse_prog();
    if (is_kw("if")) return parse_if();
    if (is_kw("true") || is_kw("false")) return parse_bool();
    if (is_kw("lambda") || is_kw("λ")) {
      input.next();
      return parse_lambda();
    }
    var tok = input.next();
    if (tok.type == "var" || tok.type == "num" || tok.type == "str")
      return tok;
    unexpected();
  });
}
```

如果看到左括号，那必须是括号表达式——因此跳过括号，调用 `parse_expression()` 并期望有一个右括号。如果看到某个关键字，就调用相应的解析器函数。如果看到常量或标识符，直接返回。如果都不行，`unexpected()` 会抛出错误。

当期望一个原子表达式并看到 `{` 时，它调用 `parse_prog` 解析表达式序列。该函数定义如下。它会在此时做一些小优化——如果 prog 为空，就直接返回 `FALSE`。如果只有单个表达式，则返回该表达式而不是 "prog" 节点。否则返回包含表达式的 "prog" 节点。

```javascript
// 我们要在多个地方使用 FALSE 节点，
// 所以我把它设为全局变量。
var FALSE = { type: "bool", value: false };

function parse_prog() {
  var prog = delimited("{", "}", ";", parse_expression);
  if (prog.length == 0) return FALSE;
  if (prog.length == 1) return prog[0];
  return { type: "prog", prog: prog };
}
```

这是 `parse_expression()` 函数。与 `parse_atom()` 不同，这个函数会尽可能向右扩展表达式，使用 `maybe_binary()`，下面会解释。

```javascript
function parse_expression() {
  return maybe_call(function(){
    return maybe_binary(parse_atom(), 0);
  });
}
```

## maybe_* 函数

这些函数检查表达式后面跟着什么，以决定是否将该表达式包装在另一个节点中，还是原样返回。

`maybe_call()` 非常简单。它接收一个预期解析当前表达式的函数。如果该表达式后面看到 `(` 标点 token，则必须是一个 "call" 节点，这正是 `parse_call()` 所做的（下面包含）。再次注意 `delimited()` 在读取参数列表时的便利性。

```javascript
function maybe_call(expr) {
  expr = expr();
  return is_punc("(") ? parse_call(expr) : expr;
}

function parse_call(func) {
  return {
    type: "call",
    func: func,
    args: delimited("(", ")", ",", parse_expression)
  };
}
```

### 运算符优先级

`maybe_binary(left, my_prec)` 用于组合二元表达式，如 `1 + 2 * 3`。正确解析它们的技巧是正确定义运算符优先级，我们先从这个开始：

```javascript
var PRECEDENCE = {
  "=": 1,
  "||": 2,
  "&&": 3,
  "<": 7, ">": 7, "<=": 7, ">=": 7, "==": 7, "!=": 7,
  "+": 10, "-": 10,
  "*": 20, "/": 20, "%": 20,
};
```

这表示 `*` 比 `+` 结合得更紧密，所以像 `1 + 2 * 3` 这样的表达式必须被解析为 `(1 + (2 * 3))`，而不是 `((1 + 2) * 3)`，后者是解析器正常操作的从左到右顺序。

技巧是读取一个原子表达式（只有 `1`）并把它传递给 `maybe_binary()`（`left` 参数），连同当前优先级（`my_prec`）。`maybe_binary` 会查看后面是什么。如果没有看到运算符，或者运算符优先级较低，则直接返回 `left`。

如果它是优先级比我们高的运算符，则将 `left` 包装在一个新的 "binary" 节点中，对于右侧，它在新的优先级水平上重复这个技巧（`*`）：

```javascript
function maybe_binary(left, my_prec) {
  var tok = is_op();
  if (tok) {
    var his_prec = PRECEDENCE[tok.value];
    if (his_prec > my_prec) {
      input.next();
      var right = maybe_binary(parse_atom(), his_prec) // (*);
      var binary = {
        type: tok.value == "=" ? "assign" : "binary",
        operator: tok.value,
        left: left,
        right: right
      };
      return maybe_binary(binary, my_prec);
    }
  }
  return left;
}
```

注意在返回二元表达式之前，我们还必须以旧的优先级水平（`my_prec`）调用 `maybe_binary`，以便在跟随更高优先级的运算符时将表达式包装在另一个表达式中。如果这很令人困惑，请一遍又一遍地阅读代码（也许试着在一些输入表达式上心算执行），直到你理解为止。

最后，由于 `my_prec` 初始为零，任何运算符都会触发 "binary" 节点的构建（或当运算符是 `=` 时为 "assign"）。

解析器中还有几个其他函数，所以我在下面包含了完整的解析函数。

## 致谢

我理解如何编写非平凡解析器的时刻是在研究 [Marijn Haverbeke](http://marijnhaverbeke.nl/) 的 [parse-js](http://marijnhaverbeke.nl/parse-js/) 库（Common Lisp）时。上面的解析器虽然是为一个简单得多的语言设计的，但以他的代码为蓝本。
