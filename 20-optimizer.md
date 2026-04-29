> 原文：[Optimizer](https://lisperator.net/pltut/compiler/optimizer)

# 优化器

编译器的最后一步是优化生成的代码。

## 优化机会

CPS 转换后的代码有很多可以优化的地方：

1. 死代码消除
2. 常量折叠
3. 内联展开
4. 尾调用优化
5. 变量消除

## 死代码消除

删除永远不会执行的代码：

```javascript
// 优化前
if (false) { foo(); } else { bar(); }

// 优化后
bar();
```

## 常量折叠

编译期计算常量表达式：

```javascript
// 优化前
1 + 2 * 3

// 优化后
7
```

## 内联展开

将简单函数调用内联：

```javascript
// 优化前
(function(x) { return x + 1; })(2)

// 优化后
3
```

## 变量消除

消除只使用一次的变量：

```javascript
// 优化前
(function(x) { return x + y; })(z)

// 优化后（如果 z 无副作用）
z + y
```

## 尾调用优化

CPS 代码天然支持尾调用优化，但可以进一步改进：

```javascript
// 优化前
function f(k) { return k(42); }

// 优化后（尾位置）
function f(k) { k(42); }
```

## 实现框架

```javascript
function optimize(code) {
  var changed;
  do {
    changed = false;
    code = walk(code);
  } while (changed);
  return code;

  function walk(exp) {
    if (!exp) return exp;

    switch (exp.type) {
      case 'num':
      case 'str':
      case 'bool':
        return exp;

      case 'binary':
        return optimize_binary(exp);

      case 'if':
        return optimize_if(exp);

      case 'call':
        return optimize_call(exp);

      case 'lambda':
        return optimize_lambda(exp);

      // ...
    }
  }

  function optimize_binary(exp) {
    var left = walk(exp.left);
    var right = walk(exp.right);

    // 常量折叠
    if (left.type === 'num' && right.type === 'num') {
      changed = true;
      return eval_binary(exp.operator, left.value, right.value);
    }

    return { type: 'binary', operator: exp.operator, left: left, right: right };
  }

  function optimize_if(exp) {
    var cond = walk(exp.cond);

    // 死代码消除
    if (cond.type === 'bool') {
      changed = true;
      return walk(cond.value ? exp.then : exp.else);
    }

    return { type: 'if', cond: cond, then: walk(exp.then), else: walk(exp.else) };
  }
}
```

## 效果对比

未优化的 fib：
```javascript
(function(k) {
  return (function(n) {
    return (function(k) {
      return n < 2 ? k(n) : ...;
    })(k);
  })(10);
})(function(x) { return x; });
```

优化后：
```javascript
// 经过优化，代码更紧凑
```

## 注意事项

优化不能改变程序语义：
- 必须保持副作用顺序
- 不能优化有副作用的表达式
- 浮点运算不能随意重排

## 总结

优化器使编译后的代码：
- 更小：减少传输和解析时间
- 更快：减少运行时开销
- 更可读：便于调试和理解
