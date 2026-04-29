> 原文：[Token stream](https://lisperator.net/pltut/parser/token-stream)

# Token 输入流

词法分析器（也称为 lexer）操作于[字符输入流](./03-input-stream.md)，返回一个具有相同接口的流对象，但 `peek()` / `next()` 返回的值是 token。token 是一个具有两个属性的对象：`type` 和 `value`。以下是支持的 token 示例：

```javascript
{ type: "punc", value: "(" }           // 标点符号：括号、逗号、分号等
{ type: "num", value: 5 }              // 数字
{ type: "str", value: "Hello World!" } // 字符串
{ type: "kw", value: "lambda" }        // 关键字
{ type: "var", value: "a" }            // 标识符
{ type: "op", value: "!=" }            // 运算符
```

空白字符和注释会被跳过，不返回 token。

为了编写词法分析器，我们需要更仔细地研究语言的语法。核心思想是根据当前字符（由 `input.peek()` 返回）来决定读取什么类型的 token：

- 首先，跳过空白字符。
- 如果 `input.eof()`，则返回 `null`。
- 如果是井号 `#`，跳过注释（行尾后重试）。
- 如果是引号，则读取字符串。
- 如果是数字，则继续读取数字。
- 如果是"字母"，则读取标识符或关键字 token。
- 如果是标点字符之一，返回标点 token。
- 如果是运算符字符之一，返回运算符 token。
- 如果以上都不是，则用 `input.croak()` 报错。

下面是 `read_next` 函数——词法分析器的"核心"——它实现了上述逻辑：

```javascript
function read_next() {
  read_while(is_whitespace);
  if (input.eof()) return null;
  var ch = input.peek();
  if (ch == "#") {
    skip_comment();
    return read_next();
  }
  if (ch == '"') return read_string();
  if (is_digit(ch)) return read_number();
  if (is_id_start(ch)) return read_ident();
  if (is_punc(ch)) return {
    type: "punc",
    value: input.next()
  };
  if (is_op_char(ch)) return {
    type: "op",
    value: read_while(is_op_char)
  };
  input.croak("Can't handle character: " + ch);
}
```

这是一个"分发器"函数，也是 `next()` 用来获取下一个 token 的核心。注意它使用了许多专注于特定 token 类型的工具函数，如 `read_string()`、`read_number()` 等。没有必要用那些函数的代码复杂化分发器，即使我们不会在其他地方调用它们。

另一个值得注意的地方是我们不会一次性消费所有输入流。每次解析器请求下一个 token 时，我们读取一个 token。如果发生解析错误，我们甚至不会到达流的末尾。

`read_ident()` 会读取允许作为标识符一部分的字符（`is_id`）。标识符必须以字母、λ 或 _ 开头，可以包含更多这样的字符、数字或以下字符之一：`?!-<>=`。因此，`foo-bar` 不会被读作三个 token，而是一个单独的标识符（一个 "var" token）。这条规则的原因是我想定义名为 `is-pair?` 或 `string>=` 的函数（抱歉，这是我体内 Lisp 程序员的习惯）。

此外，`read_ident()` 函数会对照已知关键字列表检查标识符，如果存在则返回 "kw" token，而不是 "var"。

我认为代码本身已经很清晰了，所以下面是我们语言的完整词法分析器代码。下面还有几个小注。

```javascript
function TokenStream(input) {
  var current = null;
  var keywords = " if then else lambda λ true false ";
  return {
    next: next,
    peek: peek,
    eof: eof,
    croak: input.croak
  };
  function is_keyword(x) {
    return keywords.indexOf(" " + x + " ") >= 0;
  }
  function is_digit(ch) {
    return /[0-9]/i.test(ch);
  }
  function is_id_start(ch) {
    return /[a-zλ_]/i.test(ch);
  }
  function is_id(ch) {
    return is_id_start(ch) || "?!-<>=0123456789".indexOf(ch) >= 0;
  }
  function is_op_char(ch) {
    return "+-*/%=&|<>!".indexOf(ch) >= 0;
  }
  function is_punc(ch) {
    return ",;(){}[]".indexOf(ch) >= 0;
  }
  function is_whitespace(ch) {
    return " \t\n".indexOf(ch) >= 0;
  }
  function read_while(predicate) {
    var str = "";
    while (!input.eof() && predicate(input.peek()))
      str += input.next();
    return str;
  }
  function read_number() {
    var has_dot = false;
    var number = read_while(function(ch){
      if (ch == ".") {
        if (has_dot) return false;
        has_dot = true;
        return true;
      }
      return is_digit(ch);
    });
    return { type: "num", value: parseFloat(number) };
  }
  function read_ident() {
    var id = read_while(is_id);
    return {
      type: is_keyword(id) ? "kw" : "var",
      value: id
    };
  }
  function read_escaped(end) {
    var escaped = false, str = "";
    input.next();
    while (!input.eof()) {
      var ch = input.next();
      if (escaped) {
        str += ch;
        escaped = false;
      } else if (ch == "\\") {
        escaped = true;
      } else if (ch == end) {
        break;
      } else {
        str += ch;
      }
    }
    return str;
  }
  function read_string() {
    return { type: "str", value: read_escaped('"') };
  }
  function skip_comment() {
    read_while(function(ch){ return ch != "\n" });
    input.next();
  }
  function read_next() {
    read_while(is_whitespace);
    if (input.eof()) return null;
    var ch = input.peek();
    if (ch == "#") {
      skip_comment();
      return read_next();
    }
    if (ch == '"') return read_string();
    if (is_digit(ch)) return read_number();
    if (is_id_start(ch)) return read_ident();
    if (is_punc(ch)) return {
      type: "punc",
      value: input.next()
    };
    if (is_op_char(ch)) return {
      type: "op",
      value: read_while(is_op_char)
    };
    input.croak("Can't handle character: " + ch);
  }
  function peek() {
    return current || (current = read_next());
  }
  function next() {
    var tok = current;
    current = null;
    return tok || read_next();
  }
  function eof() {
    return peek() == null;
  }
}
```

- `next()` 函数并不总是调用 `read_next()`，因为它可能之前已经被 `peek()` 过（这种情况下 `read_next()` 已经被调用，流已前进）。因此我们需要一个 `current` 变量来跟踪当前 token。

- 我们只支持普通十进制数（没有 `1E5`、十六进制、八进制）。但如果需要更多，只需修改 `read_number()`，很容易实现。

- 与 JavaScript 不同，字符串中唯一不能不转义出现的字符是引号本身和反斜杠。你需要用反斜杠转义它们。否则字符串可以包含硬换行、制表符等。我们不解释常见的转义如 `\n`、`\t` 等，尽管在 `read_string` 中修改也很简单。

现在我们有足够强大的工具来轻松编写[解析器](./06-the-parser.md)，但我建议你先看看 [AST 的描述](./05-the-ast.md)。
