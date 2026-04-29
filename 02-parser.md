> 原文：[Writing a parser](https://lisperator.net/pltut/parser/)

# 编写解析器

编写解析器是一项中等复杂度的任务，复杂程度取决于语言。本质上，它必须将一段代码（通过查看字符来检查）转换为"抽象语法树"(AST)。AST 是程序的结构化内存表示，之所以"抽象"是因为它不关心源代码具体由什么字符组成，但忠实地表示其语义。我写了单独一页来[描述我们的 AST](./05-the-ast.md)。

例如，对于以下程序文本：

```lisp
sum = lambda(a, b) {
  a + b;
};
print(sum(1, 2));
```

我们的解析器将生成以下 AST（作为 JavaScript 对象）：

```javascript
{
  type: "prog",
  prog: [
    // 第一行：
    {
      type: "assign",
      operator: "=",
      left: { type: "var", value: "sum" },
      right: {
        type: "lambda",
        vars: [ "a", "b" ],
        body: {
          // 主体应该是一个 "prog"，但因为它只包含一个表达式，
          // 我们的解析器将其简化为表达式本身。
          type: "binary",
          operator: "+",
          left: { type: "var", value: "a" },
          right: { type: "var", value: "b" }
        }
      }
    },
    // 第二行：
    {
      type: "call",
      func: { type: "var", value: "print" },
      args: [{
        type: "call",
        func: { type: "var", value: "sum" },
        args: [ { type: "num", value: 1 },
                { type: "num", value: 2 } ]
      }]
    }
  ]
}
```

编写解析器的主要难点在于未能正确组织代码。解析器应该运行在比从字符串读取字符更高的层次上。关于如何控制复杂度，有几点建议：

- 编写许多函数并保持它们短小。在每个函数中，只做一件事并做好。

- 不要试图用正则表达式解析。它们不起作用。正则表达式在[词法分析器](./04-token-stream.md)中可能有帮助，但我建议将它们限制在非常简单的事情上。

- 不要猜测。当不确定如何解析某样东西时，抛出错误并确保消息包含错误位置（行/列）。

为了保持简单，我将代码分成三部分，每部分又分成许多小函数：

- [字符输入流](./03-input-stream.md)
- [Token 输入流](./04-token-stream.md)（词法分析器）
- [解析器](./06-the-parser.md)
