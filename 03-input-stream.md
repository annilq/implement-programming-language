> 原文：[Input stream](https://lisperator.net/pltut/parser/input-stream)

# 字符输入流

这是最小的部分。我们要创建一个"流对象"，提供从字符串读取字符的操作。一个流对象有 4 个方法：

- `peek()` — 返回下一个值但不从流中移除它。
- `next()` — 返回下一个值并从流中丢弃它。
- `eof()` — 当且仅当流中没有更多值时返回 true。
- `croak(msg)` — 执行 `throw new Error(msg)`。

我包含最后一个方法的原因是流可以轻松跟踪当前位置（即行/列），这在显示错误消息时很重要。

你可以根据需要添加更多方法，但对于本教程来说这些就足够了。

字符输入流处理的是字符，所以 `next()` / `peek()` 返回的值是字符（嗯，因为 JS 没有 char 类型，它们是包含单个字符的字符串）。

下面是这个对象的完整代码，我将其称为"InputStream"。它足够小，你应该很容易理解：

```javascript
function InputStream(input) {
  var pos = 0, line = 1, col = 0;
  return {
    next: next,
    peek: peek,
    eof: eof,
    croak: croak,
  };
  function next() {
    var ch = input.charAt(pos++);
    if (ch == "\n") line++, col = 0; else col++;
    return ch;
  }
  function peek() {
    return input.charAt(pos);
  }
  function eof() {
    return peek() == "";
  }
  function croak(msg) {
    throw new Error(msg + " (" + line + ":" + col + ")");
  }
}
```

注意这不是一个标准的对象（用 `new` 创建的那种）。你只需要执行 `var stream = InputStream(string)` 就能获得一个流对象。

接下来，我们将在这个对象之上编写另一个抽象：[词法分析器](./04-token-stream.md)。
