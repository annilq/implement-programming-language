> 原文：[CPS transformer samples](https://lisperator.net/pltut/compiler/cps-transformer-samples)

# CPS 转换示例

让我们看一些 CPS 转换的具体例子，理解转换后的代码结构。

## 示例 1：简单表达式

源码：
```lisp
1 + 2 * 3
```

CPS AST（简化表示）：
```lisp
(λ(k) k(1 + 2 * 3))
```

生成的 JS：
```javascript
(function(k) { return k(1 + 2 * 3); })
```

## 示例 2：嵌套二元表达式

源码：
```lisp
a + b * c
```

CPS AST：
```lisp
(λ(k)
  (λ(a) 
    (λ(b)
      (λ(c)
        k(a + b * c)
      )(c)
    )(b)
  )(a)
)
```

每个变量依次求值，最后组合。

## 示例 3：If 表达式

源码：
```lisp
if a then b else c
```

CPS AST：
```lisp
(λ(k)
  (λ(a)
    if a then k(b) else k(c)
  )(a)
)
```

生成的 JS：
```javascript
(function(k) {
  return (function(a) {
    return a !== false ? k(b) : k(c);
  })(a);
})
```

## 示例 4：函数调用

源码：
```lisp
f(a, b)
```

CPS AST：
```lisp
(λ(k)
  (λ(f)
    (λ(a)
      (λ(b)
        f(k, a, b)
      )(b)
    )(a)
  )(f)
)
```

注意延续 k 作为第一个参数传递。

## 示例 5：递归函数

源码：
```lisp
fib = λ(n)
  if n < 2 then n
  else fib(n - 1) + fib(n - 2);
fib(10)
```

转换后，递归调用变为尾调用，不会炸栈。

## 示例 6：Let 绑定

源码：
```lisp
let (x = 1, y = 2) x + y
```

CPS AST：
```lisp
(λ(k)
  (λ(x)
    (λ(y)
      k(x + y)
    )(2)
  )(1)
)
```

## 代码大小问题

CPS 转换后代码会膨胀：

- 每个表达式多一层函数包装
- If 分支会复制延续
- 生成的 JS 代码可能是原来的 3-5 倍

需要优化来减少膨胀。

## 运行时支持

编译后的代码需要运行时提供：

```javascript
var FALSE = false;

// 原语函数需要接收延续
function print(k, x) {
  console.log(x);
  k(false);
}
```

## 性能对比

| 版本 | fib(27) 时间 |
|------|-------------|
| 原始解释器 | ~1000ms |
| CPS 解释器 | ~4000ms |
| 直接编译 | ~20ms |
| CPS 编译 | ~100ms |

CPS 编译比直接编译慢，但支持无限递归。
