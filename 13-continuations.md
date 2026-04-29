> 原文：[Continuations](https://lisperator.net/pltut/cps-evaluator/continuations)

# 延续

现在我们的求值器以"延续传递风格"实现，所有函数——无论是用新 λ 语言定义的，还是在 JavaScript 中定义的原语——都接收回调作为第一个参数来用结果调用（虽然这个参数对原语是显式的，但对 λ 语言定义的函数是不可见的）。

那个回调代表程序的整个未来。接下来要做什么的完整表示。我们称之为"当前延续"，在代码中用变量名 `k` 表示。

首先，如果我们从不调用延续，程序就会停止。我们不能从 λ 语言做到这一点，因为 make_lambda 创建的函数总是会调用其延续。但我们可以从原语做到。我在此页面包含以下原语来说明：

```javascript
globalEnv.def("halt", function(k){});
```

这是一个什么都不做的函数。它接收一个延续 `k` 但不调用它。

如果删除 `halt()`，输出是 `foo / bar / ***Result: false`（因为最后一个 `println` 返回 false）。但加了 `halt()`，输出只有 "foo"。甚至没有结果，因为 `halt()` 不调用延续——所以我们传给 `evaluate` 的显示 `***Result` 行的回调永远不会到达。调用者函数永远不会注意到程序停止了。如果你在做 NodeJS，你可能已经用这把枪打了自己的脚。

假设我们想写一个"sleep"函数，延迟程序但不冻结浏览器（所以不用脏循环）。我们可以简单地将其作为原语实现：

```javascript
globalEnv.def("sleep", function(k, milliseconds){
  setTimeout(function(){
    Execute(k, [ false ]); // 延续需要值，传 false
  }, milliseconds);
});
```

一个小麻烦是我们必须用 Execute，因为 setTimeout 会放弃当前栈帧。直接调用 `k(false)` 不会被我们的循环包裹，在第一个 Continuation 异常时会失败。以下是如何使用：（也试试快速点击 Run 几次，看调用"并行"运行）：

这是纯 JavaScript 做不到的，除非手动用延续传递风格重写代码（而且不能用 for 循环）：

```javascript
(function loop(n){
  if (n < 10) {
    console.log(n);
    setTimeout(function(){
      loop(n + 1);
    }, 250);
  } else {
    println("And we're done"); // 程序其余部分在这里
  }
})(0);
```

想象一些包装 NodeJS 文件系统 API 的原语：

```javascript
globalEnv.def("readFile", function(k, filename){
  fs.readFile(filename, function(err, data){
    // 错误处理更复杂，暂且忽略
    Execute(k, [ data ]); // 希望清楚为什么需要 Execute
  });
});
globalEnv.def("writeFile", function(k, filename, data){
  fs.writeFile(filename, data, function(err){
    Execute(k, [ false ]);
  });
});
```

有了它们，我们可以在 λ 语言中这样做：

```lisp
copyFile = λ(source, dest) {
  writeFile(dest, readFile(source));
};
copyFile("foo.txt", "bar.txt");
```

这是异步的。不再有回调地狱。

这是一个更令人困惑的例子。我写了以下原语：

```javascript
globalEnv.def("twice", function(k, a, b){
  k(a);
  k(b);
});
```

它接收两个参数 `a` 和 `b`，并对每个参数调用延续两次。让我们运行一个例子：

如果你从未接触过延续，输出很奇怪，我让你自己弄清楚。只给一个提示：点击"Run"时，这个程序运行一次；但它向调用者返回两次！

## 泛化：CallCC

到目前为止，我们只能通过编写原语函数（在 JS 中）来玩火。λ 语言中没有拦截当前延续的方法。CallCC 原语填补了这个空白。名字是 Scheme 的 call-with-current-continuation 的缩写（在 Scheme 中也常拼写为 call/cc）。

```javascript
globalEnv.def("CallCC", function(k, f){
  f(k, function CC(discarded, ret){
    k(ret);
  });
});
```

它将当前延续"具体化"为一个可以直接从新 λ 语言调用的函数。该函数将忽略自己的延续（discarded），而调用 CallCC 拥有的原始延续。

使用这个工具，我们可以（直接用 λ 语言实现，不是原语！）实现以前无法想象的各种控制操作符，从异常到 return。让我们从后者开始。

### return 的实现

我们的 `foo` 函数接收一个实际上充当 JS 的 `return` 语句的参数（只是它像普通函数一样被调用，因为这正是它的本质）。它放弃自己当前的延续（本应打印 "bar"），提前从函数退出，带给定返回值（"DONE"）。当然，这只有在嵌套 CallCC 中才能工作，把延续作为 return 传递。我们可以提供一个包装器：

优点是现在调用 foo 时不需要用 CallCC。当然，如果不需要甚至命名 return 为函数参数，或使用 with-return，那就更好了，但我们的 λ 语言不允许从自身扩展语法，所以至少要修改解析器（Lisp +1）。

### 简单回溯

假设我们要写一个程序，找出所有乘积为 84 的正整数对（最大100）。这不是难题，你可能想象两个嵌套循环来解决，但这里我们采用不同方法。我们将实现两个函数：`guess` 和 `fail`。前者选择一个数字，后者告诉它"尝试另一个值"。我们将这样使用它们：

```lisp
a = guess(1); # 返回某个 >= 1 的数
b = guess(a); # 返回某个 >= a 的数
if a * b == 84 {
  # 找到解：
  print(a); print(" x "); println(b);
};
fail(); # 回到最后一个 `guess` 并尝试另一个值
```

我们可以进一步优化，注意到 a 大于 84 平方根时或 b 大于 84/a 时继续是没有意义的。为此我们可以让 guess 接收两个参数：start 和 end，只在范围内选择数字。但这情况我先放过，继续讨论延续。

### Common Lisp 的 catch 和 throw

我们将实现两个构造：catch 和 throw。它们可以这样用：

```lisp
f1 = λ() {
  throw("foo", "EXIT");
  print("not reached");
};
println(catch("foo", λ() {
  f1();
  print("not reached");
})); # 打印 EXIT
```

解释一下，`catch(TAG, function)` 会安装一个捕获 TAG "异常"的钩子，并调用该函数。`throw(TAG, value)` 会跳回到该 TAG 最内层的 catch，使其返回 value。无论是 catch 函数正常退出还是通过 throw，"动态范围"结束后钩子会被卸载。

下面是粗略实现：

```lisp
## 没有 catch 处理器时，throw 只打印错误。
## 更好的做法是提供 `error` 原语
## 抛出 JavaScript 异常。但我先跳过。
throw = λ(){
  println("ERROR: No more catch handlers!");
  halt();
};

catch = λ(tag, func){
  CallCC(λ(k){
    let (rethrow = throw, ret) {
      ## 安装捕获给定 tag 的新处理器
      throw = λ(t, val) {
        throw = rethrow; # 无论如何恢复保存的处理器
        if t == tag then k(val)
        else throw(t, val);
      };
      ## 然后调用我们的函数并保存结果
      ret = func();
      ## 如果函数正常返回（不是通过 throw）
      ## 我们会到这里。恢复旧处理器。
      throw = rethrow; # XXX
      ## 并返回结果。
      ret;
    };
  });
};
```

## 原力的黑暗面

在上面 catch 的描述中，我说钩子在 catch 的"动态范围"结束后被卸载。看代码似乎是这样，但 CallCC 的力量允许人们绕过这一点。哲学上，有两种立场。我倾向于"把权力交给人民"——允许用户颠覆语言未必是坏事。但在这种情况下，我认为是，因为如果 catch/throw 不遵守承诺，对用户来说会相当混乱而非帮助。

搞砸的方法很简单。你会调用保存在 catch 之外的延续。然后之前的 throw 处理器不会被恢复，因为 catch 甚至不知道你退出了块。例如：

上面代码显示 "After catch" 两次，然后 "ERROR: No more catch handlers!"。正确的操作应该是只显示 "After catch" 一次，然后错误。但通过用保存在 catch 动态范围之外的延续退出函数，catch 定义中标记 "XXX" 的行永远不会到达，所以旧的 throw 处理器不会被恢复，catch 之外的 throw 调用会直接跳回。

（要正确实现异常，我们需要分隔延续。在[实现 yield](./14-yield.md) 中讨论。）

这是反对 CallCC 的众多有效论据之一（强调：反对 CallCC 提供的无分隔延续）。尽管我喜欢 CallCC，我相信最好让无分隔延续停留在原语层，不要暴露 CallCC 让它们成为一等公民。不过，我确实觉得延续很迷人，我认为对这个概念的透彻理解对于实现其他真正有用的构造至关重要。

接下来我们将开始[编译器](./15-compiling-to-js.md)——让这东西变快！
