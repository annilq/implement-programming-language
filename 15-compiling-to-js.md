> 原文：[Compiling to JS](https://lisperator.net/pltut/compiler/)

# 编译到 JavaScript

下一步是编写编译器。与解释器不同，编译器不需要执行代码，只需生成等价的 JavaScript 源码。

## 基本思路

编译器接收 AST，遍历它，为每个节点生成 JavaScript 代码。最简单的方式是直接映射：

- `num`、`str`、`bool` → 直接输出
- `var` → 变量引用
- `binary` → JavaScript 二元表达式
- `assign` → 赋值表达式
- `if` → JavaScript 条件表达式
- `lambda` → JavaScript 函数表达式
- `call` → 函数调用
- `prog` → 语句块
- `let` → IIFE 或 let 语句

但这样会失去 λ 语言的一些语义优势（如延续）。

## CPS 编译

为了保留延续传递风格的语义优势，我们可以：

1. 先将 AST 转换为 CPS 形式
2. 再从 CPS AST 生成 JavaScript

这样生成的代码自然支持深层递归，因为所有函数调用都是尾调用。

## 编译流程

```
源代码 → 解析 → AST → CPS转换 → CPS AST → JS代码生成 → JavaScript代码
```

## 环境处理

直接编译时，我们需要决定如何处理变量：

方案 A：直接使用 JavaScript 变量
- 优点：高效
- 缺点：需要正确处理作用域，可能变量名冲突

方案 B：使用环境对象（像解释器那样）
- 优点：语义正确
- 缺点：性能开销

方案 C：闭包转换
- 优点：高效且正确
- 缺点：实现复杂

我们选择方案 A，使用 JavaScript 的作用域规则。

## make_js 函数

主函数接收 AST 并返回 JavaScript 代码字符串：

```javascript
function make_js(exp) {
  return js(exp);

  function js(exp) {
    switch (exp.type) {
      case "num":
      case "str":
      case "bool":
        return js_atom(exp);
      case "var":
        return js_var(exp);
      case "binary":
        return js_binary(exp);
      // ... 其他情况
    }
  }
}
```

每种节点类型有对应的生成函数。

## 基本表达式

```javascript
function js_atom(exp) {
  return JSON.stringify(exp.value);
}

function js_var(exp) {
  return make_var(exp.value);
}

function js_binary(exp) {
  return '(' + js(exp.left) + exp.operator + js(exp.right) + ')';
}
```

## 函数定义

Lambda 表达式编译为 JavaScript 函数：

```javascript
function js_lambda(exp) {
  var code = 'function';
  if (exp.name) code += ' ' + exp.name;
  code += '(' + exp.vars.join(', ') + ')';
  code += '{ return ' + js(exp.body) + '; }';
  return code;
}
```

## 函数调用

```javascript
function js_call(exp) {
  return js(exp.func) + '(' + exp.args.map(js).join(', ') + ')';
}
```

## Let 表达式

最简单的实现是转换为 IIFE：

```javascript
function js_let(exp) {
  if (exp.vars.length === 0) return js(exp.body);
  var name = exp.vars[0].name;
  var def = exp.vars[0].def || 'false';
  return '(function(' + name + '){' +
         ' return ' + js({ type: 'let', vars: exp.vars.slice(1), body: exp.body }) +
         '; })(' + js(def) + ')';
}
```

或者使用 ES6 let：

```javascript
function js_let(exp) {
  var vars = exp.vars.map(function(v) {
    return v.name + ' = ' + js(v.def || FALSE);
  }).join(', ');
  return '(function(){ let ' + vars + '; return ' + js(exp.body) + '; })()';
}
```

## 下一步

这只是基本的代码生成。要获得完整的编译器，我们还需要：

1. CPS 转换——确保深层递归工作
2. 优化——减少生成代码的大小
3. 运行时支持——提供原语函数

接下来的页面会详细讨论这些内容。
