> 原文：[How fast are we?](https://lisperator.net/pltut/eval1/speed)

# 执行速度如何？

简短回答：狗一样慢！

让我们测试一下。我们将使用[斐波那契数](http://en.wikipedia.org/wiki/Fibonacci_number)的双重递归函数，因为它不需要太多栈空间，但执行时间随着 n 增长呈指数级增长。我们将比较这个函数在纯 JavaScript 和我们 λ 语言中的执行时间。

我在此页面中包含了以下原语：

```javascript
globalEnv.def("fibJS", function fibJS(n){
  if (n < 2) return n;
  return fibJS(n - 1) + fibJS(n - 2);
});

globalEnv.def("time", function(fn){
  var t1 = Date.now();
  var ret = fn();
  var t2 = Date.now();
  println("Time: " + (t2 - t1) + "ms");
  return ret;
});
```

`time` 接收一个函数并打印执行它花费的时间。让我们运行以下程序：

在我的机器上，使用 Google Chrome，最后一个 n (27) 时我们的 λ 语言需要超过一秒，而纯 JavaScript 只需 4 毫秒。这当然完全不能接受。

我们可以也将会把 λ 语言编译为 JavaScript。为了弥补有限的递归，我们可以添加循环关键字（for / while）；复杂数据结构如对象或数组甚至异常——所有这些都可以由底层语言 JavaScript 的相同特性处理。但这有什么意义呢？JS 有缺陷，对吧，但在它之上简单覆盖[另一种语法](http://coffeescript.org/)不会给我们带来任何荣耀。

所以我想在这个教程中提供更多思考素材，我们将探索[延续传递风格求值器](./11-cps-evaluator.md)，稍微玩一下[延续](./13-continuations.md)，然后是一个能编译到几乎高效 JavaScript 但带来 JavaScript 没有的重要语义能力的[编译器](./15-compiling-to-js.md)。

我们正在尝试构建比宿主语言更好的东西。速度很重要，但不是唯一目标。
