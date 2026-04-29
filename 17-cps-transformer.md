> 原文：[CPS transformer](https://lisperator.net/pltut/compiler/cps-transformer)

# CPS 转换器

CPS 转换器将 AST 转换为延续传递风格的 AST。

## 什么是 CPS AST

在 CPS AST 中：

- 每个表达式都接收一个延续参数 `k`
- 不使用 return，而是用 `k(result)` 返回值
- 函数调用变成尾调用

例如，原 AST：

```
1 + 2 * 3
```

转换为：

```
k(1 + 2 * 3)
```

或者更精确地说：

```
(λ(x) k(1 + x))(2 * 3)
```

## 转换框架

```javascript
function cps(exp, k) {
  switch (exp.type) {
    case "num":
    case "str":
    case "bool":
      return k(exp);
    case "var":
      return k(exp);
    case "assign":
      return cps(exp.right, function(right) {
        return k({ type: 'assign', left: exp.left, right: right });
      });
    case "binary":
      return cps(exp.left, function(left) {
        return cps(exp.right, function(right) {
          return k({ type: 'binary', operator: exp.operator, left: left, right: right });
        });
      });
    // ...
  }
}
```

## 原子值和变量

对于不涉及控制流的表达式，直接用延续包裹：

```javascript
case "num":
case "str":
case "bool":
  return k(exp);

case "var":
  return k(exp);
```

## 赋值

先求值右侧，再构造赋值节点：

```javascript
case "assign":
  return cps(exp.right, function(right) {
    return k({ type: 'assign', left: exp.left, right: right });
  });
```

## 二元表达式

依次求值左右操作数：

```javascript
case "binary":
  return cps(exp.left, function(left) {
    return cps(exp.right, function(right) {
      return k({ type: 'binary', operator: exp.operator, left: left, right: right });
    });
  });
```

## Let 表达式

处理变量定义：

```javascript
case "let":
  return (function loop(i) {
    if (i < exp.vars.length) {
      var v = exp.vars[i];
      if (v.def) {
        return cps(v.def, function(def) {
          v.def = def;
          return loop(i + 1);
        });
      }
      return loop(i + 1);
    }
    return cps(exp.body, k);
  })(0);
```

## If 表达式

关键部分：条件分支需要克隆延续：

```javascript
case "if":
  return cps(exp.cond, function(cond) {
    return {
      type: 'if',
      cond: cond,
      then: cps(exp.then, k),
      else: exp.else ? cps(exp.else, k) : FALSE
    };
  });
```

问题：延续 `k` 被复制到两个分支。如果 `k` 是大表达式，会导致代码膨胀。

解决方案：使用 `call` 节点：

```javascript
case "if":
  return cps(exp.cond, function(cond) {
    var k_id = gensym('k');
    return {
      type: 'call',
      func: { type: 'lambda', vars: [k_id], body: {
        type: 'if',
        cond: cond,
        then: cps(exp.then, { type: 'var', value: k_id }),
        else: exp.else ? cps(exp.else, { type: 'var', value: k_id }) : FALSE
      }},
      args: [make_lambda([], k)]
    };
  });
```

## Lambda 表达式

Lambda 的主体需要接收延续参数：

```javascript
case "lambda":
  var k_id = gensym('k');
  var body = cps(exp.body, function(x) {
    return { type: 'call', func: { type: 'var', value: k_id }, args: [x] };
  });
  return k({
    type: 'lambda',
    name: exp.name,
    vars: [k_id].concat(exp.vars),
    body: body
  });
```

## 函数调用

调用者提供延续：

```javascript
case "call":
  return cps(exp.func, function(func) {
    return (function loop(i) {
      if (i < exp.args.length) {
        return cps(exp.args[i], function(arg) {
          exp.args[i] = arg;
          return loop(i + 1);
        });
      }
      return {
        type: 'call',
        func: func,
        args: [make_lambda([], k)].concat(exp.args)
      };
    })(0);
  });
```

## 序列

序列中每个表达式都要用延续：

```javascript
case "prog":
  return (function loop(i) {
    if (i < exp.prog.length) {
      return cps(exp.prog[i], function(val) {
        if (i === exp.prog.length - 1) {
          return k(val);
        }
        return loop(i + 1);
      });
    }
    return k(FALSE);
  })(0);
```

## 辅助函数

```javascript
function make_lambda(vars, body) {
  return { type: 'lambda', vars: vars, body: body };
}

function gensym(base) {
  return base + (gensym.counter++ | 0);
}
gensym.counter = 0;
```

## 测试

CPS 转换后的 AST 可以被普通代码生成器处理，生成的代码自然支持尾递归优化。

## 下一步

生成的代码可能很冗长，需要优化。见[下一节](./18-cps-transformer-samples.md)的示例和[再下一节](./19-cps-transformer-improvements.md)的改进。
