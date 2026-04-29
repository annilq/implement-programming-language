> 原文：[Yield (advanced)](https://lisperator.net/pltut/cps-evaluator/yield)

# 实现 yield（进阶）

这节内容较长，涵盖分隔延续和 ES6 yield。可作为选读内容。

首先看 yield 的一些使用示例：

```lisp
foo = with-yield(λ(yield){
  yield(1);
  yield(2);
  yield(3);
  "DONE";
});

println(foo()); # 打印 1
println(foo()); # 打印 2
println(foo()); # 打印 3
println(foo()); # 打印 DONE
```

调用时，yield 停止函数执行并返回一个值。目前很像 return。但再次调用函数时，它从上次 yield 离开的地方继续，如上例打印 1, 2, 3, DONE。

一个更实际的用法：

```lisp
fib = with-yield(λ(yield){
  let loop (a = 1, b = 1) {
    yield(b);
    loop(b, a + b);
  };
});

## 打印前50个斐波那契数
let loop (i = 0) {
  if i < 50 {
    println(fib());
    loop(i + 1);
  };
};
```

fib 函数包含无限循环，没有终止条件。但 yield 中断该循环并返回当前数字。再次调用函数时从离开处继续，所以打印前50个数字只需调用50次函数。

这个程序也比双重递归版本的 fib 快得多，因为它内部跟踪前两个值，只返回下一个。

## 一次失败的实现尝试

我不会浪费你的时间在失败的尝试上，除非有宝贵的教训，所以请耐心。

要实现 yield，似乎我们需要保存函数的初始延续。我们需要它能提前退出，就像 return。但在真正从 yield 返回之前，我们还必须保存 yield 自己的延续，以便稍后能返回函数内的那个点。至少看起来是这样。我们可以尝试这样实现：

```lisp
with-yield = λ(func) {
  ## with-yield 返回无参函数
  λ() {
    CallCC(λ(kret){ # kret 是"返回"延续
      let (yield) {

        ## 定义 yield
        yield = λ(value) { # yield 接收要返回的值
          CallCC(λ(kyld){ # kyld 是 yield 的延续
            kret(value);  # 返回值
            # 程序到这里停止！
            # ...等等，有bug...
          });
        };

        # 以 yield 为参数调用 func
        func(yield);
        # 如果正常返回，返回 false
        kret(false);
      };
    });
  };
};
```

看起来足够简单。但如果你运行一个示例，你会注意到一个严重问题：第二个 yield 调用不会返回程序控制权。第二次调用 foo() 时，程序打印出第一个 yield 返回的值后立即停止。

问题在于 CallCC 捕获的延续是无分隔的——它包含整个未来。当第一次 yield 时，我们捕获一个延续，如果调用它，程序恰好从那里继续。但如果我们在同一个 foo() 调用中再次 yield（调用 foo() 实际上会再次调用 yield），那个 yield 自己会调用保存的返回延续——但那会跳转回第一次 yield 之后的位置，丢失第二次 yield 保存的延续。

核心问题是 yield 的延续应该跳转回调用者，不应该跳转回第一次 yield 之后的位置。

这暗示我们需要的是分隔延续。

## 分隔延续

分隔延续是"有范围"的——它们不会包含程序的整个未来，只包含到某个定界点的部分。有分隔延续时，我们可以实现 yield，因为捕获的延续会在某个定界点结束，再次 yield 时不会干扰。

分隔延续的常用原语是 reset 和 shift。它们这样工作：

- `reset(thunk)` 设置一个定界点，调用 thunk。
- `shift(func)` 捕获当前延续直到最近的 reset，传给 func。

具体来说，当我们调用 `shift(func)` 时：
1. 找到最近的 reset 定界点。
2. 捕获从当前位置到那个 reset 的延续。
3. 用这个延续调用 `func`。

这个延续是有分隔的——如果调用它，控制会回到 shift 的位置，但只执行到最近的 reset。

## 用 reset/shift 实现 yield

有了分隔延续，实现 yield 变得直接：

```lisp
with-yield = λ(func) {
  let (yield_k = false) {
    λ() {
      reset(λ(){
        let (yield) {
          yield = λ(value) {
            shift(λ(k){
              yield_k = k; # 保存延续以备后用
              value;       # 返回值给调用者
            });
          };
          func(yield);     # 调用原始函数
        };
      });
      if yield_k then yield_k(false) else false;
    };
  };
};
```

这次：
1. `with-yield` 返回一个函数。
2. 每次调用时，`reset` 建立定界点。
3. 在内部，我们定义 `yield`，它使用 `shift` 捕获到 reset 的延续。
4. `shift` 把这个延续保存到 `yield_k`，返回值给调用者。
5. 下次调用时，如果有保存的延续 `yield_k`，就调用它，从上次 yield 处继续。

## 实现 reset 和 shift

我们需要把这些实现为原语。核心思想是维护一个栈来跟踪定界点：

```javascript
var pstack = [];

globalEnv.def("reset", function(k, thunk){
  pstack.push(k);
  thunk(k);
});

globalEnv.def("shift", function(k, f){
  f(function(discarded, ret){
    var kont = pstack.pop();
    kont(ret);
  });
});
```

但实际实现需要更精细的处理，确保延续正确保存和恢复。

## CallCC 版本

如果我们不能定义原语，只有 CallCC，仍然可以实现分隔延续。以下代码使用列表维护栈：

```lisp
pstack = NIL;

goto = false;

reset = λ(th) {
  CallCC(λ(k){
    pstack = cons(k, pstack);
    goto(th);
  });
};

shift = λ(f) {
  CallCC(λ(k){
    goto(λ(){
      f(λ(v){
        CallCC(λ(k1){
          pstack = cons(k1, pstack);
          k(v);
        });
      });
    });
  });
};

let (v = CallCC( λ(k){ goto = k; k(false) } )) {
  if v then let (r = v(), h = car(pstack)) {
    pstack = cdr(pstack);
    h(r);
  }
};
```

这段代码最棘手的是如何实现 goto 以及为什么必须那样做。我留给你自己去弄清楚。
