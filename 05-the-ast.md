> 原文：[The AST](https://lisperator.net/pltut/parser/the-ast)

# AST 描述

如前所述，解析器会构建一个忠实地表示程序语义的结构。AST 节点是一个普通的 JavaScript 对象，它有一个 `type` 属性指定节点类型，以及取决于特定类型的附加信息。

## 简要说明：

- [num](#numbers-num) `{ type: "num", value: NUMBER }`
- [str](#strings-str) `{ type: "str", value: STRING }`
- [bool](#booleans-bool) `{ type: "bool", value: true or false }`
- [var](#identifiers-var) `{ type: "var", value: NAME }`
- [lambda](#functions-lambda) `{ type: "lambda", vars: [ NAME... ], body: AST }`
- [call](#function-calls-call) `{ type: "call", func: AST, args: [ AST... ] }`
- [if](#conditionals-if) `{ type: "if", cond: AST, then: AST, else: AST }`
- [assign](#assignment-assign) `{ type: "assign", operator: "=", left: AST, right: AST }`
- [binary](#binary-expressions-binary) `{ type: "binary", operator: OPERATOR, left: AST, right: AST }`
- [prog](#sequences-prog) `{ type: "prog", prog: [ AST... ] }`
- [let](#block-scoped-variables-let) `{ type: "let", vars: [ VARS... ], body: AST }`

## 示例：

### 数字 ("num")

```
123.5
→
{ type: "num", value: 123.5 }
```

### 字符串 ("str")

```
"Hello World!"
→
{ type: "str", value: "Hello World!" }
```

### 布尔值 ("bool")

```
true
false
→
{ type: "bool", value: true }
{ type: "bool", value: false }
```

### 标识符 ("var")

```
foo
→
{ type: "var", value: "foo" }
```

### 函数 ("lambda")

```
lambda (x) 10   # 或
λ (x) 10
```

稍后我们会添加可选的 `name` 属性以支持命名函数，但解析器的第一版不会有这个。

```
→
{
  type: "lambda",
  vars: [ "x" ],
  body: { type: "num", value: 10 }
}
```

### 函数调用 ("call")

```
foo(a, 1)
→
{
  "type": "call",
  "func": { "type": "var", "value": "foo" },
  "args": [
    { "type": "var", "value": "a" },
    { "type": "num", "value": 1 }
  ]
}
```

### 条件语句 ("if")

```
if foo then bar else baz
→
{
  "type": "if",
  "cond": { "type": "var", "value": "foo" },
  "then": { "type": "var", "value": "bar" },
  "else": { "type": "var", "value": "baz" }
}
```

else 分支是可选的：

```
if foo then bar
→
{
  "type": "if",
  "cond": { "type": "var", "value": "foo" },
  "then": { "type": "var", "value": "bar" }
}
```

### 赋值 ("assign")

```
a = 10
→
{
  "type": "assign",
  "operator": "=",
  "left": { "type": "var", "value": "a" },
  "right": { "type": "num", "value": 10 }
}
```

### 二元表达式 ("binary")

```
x + y * z
→
{
  "type": "binary",
  "operator": "+",
  "left": { "type": "var", "value": "x" },
  "right": {
    "type": "binary",
    "operator": "*",
    "left": { "type": "var", "value": "y" },
    "right": { "type": "var", "value": "z" }
  }
}
```

### 序列 ("prog")

```
{
  a = 5;
  b = a * 2;
  a + b;
}
→
{
  "type": "prog",
  "prog": [
    {
      "type": "assign",
      "operator": "=",
      "left": { "type": "var", "value": "a" },
      "right": { "type": "num", "value": 5 }
    },
    {
      "type": "assign",
      "operator": "=",
      "left": { "type": "var", "value": "b" },
      "right": {
        "type": "binary",
        "operator": "*",
        "left": { "type": "var", "value": "a" },
        "right": { "type": "num", "value": 2 }
      }
    },
    {
      "type": "binary",
      "operator": "+",
      "left": { "type": "var", "value": "a" },
      "right": { "type": "var", "value": "b" }
    }
  ]
}
```

### 块作用域变量 ("let")

```
let (a = 10, b = a * 10) {
  a + b;
}
```

解析器的第一版不会实现这种节点类型，我们会稍后添加。

```
→
{
  "type": "let",
  "vars": [
    {
      "name": "a",
      "def": { "type": "num", "value": 10 }
    },
    {
      "name": "b",
      "def": {
        "type": "binary",
        "operator": "*",
        "left": { "type": "var", "value": "a" },
        "right": { "type": "num", "value": 10 }
      }
    }
  ],
  "body": {
    "type": "binary",
    "operator": "+",
    "left": { "type": "var", "value": "a" },
    "right": { "type": "var", "value": "b" }
  }
}
```
