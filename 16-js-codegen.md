> 原文：[JS code generator](https://lisperator.net/pltut/compiler/js-codegen)

# JavaScript 代码生成器

完整的代码生成器将 AST 转换为 JavaScript 源码。

## 框架结构

```javascript
function make_js(exp) {
  return toplevel(exp);
}

function toplevel(exp) {
  return js(exp);

  function js(exp) {
    switch (exp.type) {
      case "num":
      case "str":
      case "bool":
        return js_atom(exp);
      case "var":
        return js_var(exp);
      case "assign":
        return js_assign(exp);
      case "binary":
        return js_binary(exp);
      case "if":
        return js_if(exp);
      case "lambda":
        return js_lambda(exp);
      case "let":
        return js_let(exp);
      case "prog":
        return js_prog(exp);
      case "call":
        return js_call(exp);
      default:
        throw new Error("Dunno how to make_js for " + exp.type);
    }
  }
}
```

## 原子值

```javascript
function js_atom(exp) {
  return JSON.stringify(exp.value);
}
```

## 变量引用

需要确保不与 JavaScript 保留字冲突：

```javascript
function js_var(exp) {
  return make_var(exp.value);
}

function make_var(name) {
  return name;
}
```

## 赋值

```javascript
function js_assign(exp) {
  return js(exp.left) + ' = ' + js(exp.right);
}
```

## 二元表达式

```javascript
function js_binary(exp) {
  return '(' + js(exp.left) + ' ' + exp.operator + ' ' + js(exp.right) + ')';
}
```

## 条件表达式

```javascript
function js_if(exp) {
  return '(' + js(exp.cond) + ' !== false ? ' + js(exp.then) + ' : ' +
         (exp.else ? js(exp.else) : 'false') + ')';
}
```

## Lambda 表达式

```javascript
function js_lambda(exp) {
  var code = '(function';
  if (exp.name) code += ' ' + exp.name;
  code += '(' + exp.vars.join(', ') + ')';
  code += '{ return ' + js(exp.body) + '; })';
  return code;
}
```

## Let 表达式

转换为 IIFE：

```javascript
function js_let(exp) {
  if (exp.vars.length === 0) return js(exp.body);

  var first = exp.vars[0];
  var rest = { type: 'let', vars: exp.vars.slice(1), body: exp.body };

  var name = first.name;
  var def = first.def ? js(first.def) : 'false';

  return '(function(' + name + '){ return ' + js(rest) + '; })(' + def + ')';
}
```

## 序列

```javascript
function js_prog(exp) {
  if (exp.prog.length === 0) return 'false';
  if (exp.prog.length === 1) return js(exp.prog[0]);

  return '(function(){ ' +
         exp.prog.map(function(e) { return js(e) + ';'; }).join(' ') +
         ' return ' + js(exp.prog[exp.prog.length - 1]) + '; })()';
}
```

## 函数调用

```javascript
function js_call(exp) {
  return js(exp.func) + '(' + exp.args.map(js).join(', ') + ')';
}
```

## FALSE 常量

```javascript
var FALSE = { type: 'bool', value: false };
```

## 完整代码

编译器完整代码约100行。生成的 JavaScript 代码虽然可读性不佳，但功能正确。

## 下一步

直接编译的代码仍然受 JavaScript 栈限制。要支持无限递归，我们需要将 AST 转换为 CPS 形式再生成代码——见下一节[CPS 转换器](./17-cps-transformer.md)。
