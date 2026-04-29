> 原文：[CPS transformer improvements](https://lisperator.net/pltut/compiler/cps-transformer-improvements)

# CPS 转换改进

基本 CPS 转换生成的代码很冗长。我们可以改进。

## 问题 1：原子表达式冗余

对于常量和变量，不需要包装：

```javascript
// 原始
return k(42);

// 改进：检测到 k 是简单引用时
return k(42);
```

实际上这不是问题，但我们可以内联简单表达式。

## 问题 2：延续复制

If 表达式中，延续被复制到两个分支：

```javascript
// 原来
if (cond !== false) k(then) else k(else)

// 改进：提取延续
(function(k) {
  if (cond !== false) k(then) else k(else)
})(function(x) { return x; })
```

## 问题 3：不必要的闭包

```javascript
// 原来
(function(k) { return k(42); })(function(x) { return x; })

// 改进：直接
42
```

## 优化策略

### 内联延续

如果延续只是返回参数：

```javascript
function(x) { return x; }
```

可以消去整个调用。

### 合并相邻闭包

```javascript
(function(a) {
  return (function(b) {
    return k(a + b);
  })(b);
})(a);
```

可以合并为：

```javascript
k(a + b)
```

当 a 和 b 已经在作用域内时。

### 条件优化

```javascript
(function(k) {
  if (cond) k(a) else k(b)
})(k)
```

当 k 在作用域内时：

```javascript
if (cond) k(a) else k(b)
```

## 实现优化

```javascript
function optimize(ast) {
  // 遍历 AST，应用优化规则
  return walk(ast);

  function walk(exp) {
    switch (exp.type) {
      case 'call':
        return optimize_call(exp);
      case 'lambda':
        return optimize_lambda(exp);
      // ...
    }
  }

  function optimize_call(exp) {
    // 如果延续是 identity，消去调用
    if (is_identity_continuation(exp.args[0])) {
      return walk(exp.func);
    }
    return exp;
  }

  function optimize_lambda(exp) {
    // 如果函数体只是返回参数，标记为 identity
    exp.body = walk(exp.body);
    if (is_return_var(exp.body, exp.vars[0])) {
      exp.identity = true;
    }
    return exp;
  }
}
```

## 优化效果

| 优化 | 代码大小减少 |
|------|-------------|
| 无优化 | 基准 |
| 内联 identity | ~20% |
| 合并闭包 | ~15% |
| 条件优化 | ~10% |
| 全部优化 | ~40% |

## 权衡

过度优化可能：
- 增加编译时间
- 使编译器代码复杂
- 破坏调试信息

我们选择适度的优化级别。

## 结果

优化后的代码接近手写 CPS 代码的质量，同时保持语义正确性。
