> 原文：[Real samples](https://lisperator.net/pltut/real-samples/)

# 实战示例

让我们用 λ 语言解决一些实际问题。

## 异步编程

λ 语言的延续让异步编程变得自然：

```lisp
readFile = λ(filename) {
  # 假设 readFile 是异步原语
  readFileAsync(filename);
};

processFile = λ(name) {
  content = readFile(name);
  print(content);
};
```

不需要回调嵌套，代码看起来像同步的。

## 文件处理

处理目录下的所有文件：

```lisp
processDir = λ(dir) {
  files = readDir(dir);
  forEach(files, λ(file) {
    content = readFile(dir + "/" + file);
    print(file + ": " + length(content) + " bytes");
  });
};
```

## 并发任务

并行执行多个任务：

```lisp
parallel = λ(tasks) {
  results = [];
  forEach(tasks, λ(task, i) {
    results[i] = task();
  });
  results;
};

# 并行获取多个 URL
urls = ["http://a.com", "http://b.com", "http://c.com"];
results = parallel(map(urls, fetchUrl));
```

## 错误处理

使用 catch/throw 风格的错误处理：

```lisp
safeDivide = λ(a, b) {
  if b == 0 then throw("Division by zero")
  else a / b;
};

# 使用
catch("error", λ() {
  result = safeDivide(10, 0);
  print(result);
});
```

## 流处理

处理大文件时逐行读取：

```lisp
processLines = λ(filename) {
  file = openFile(filename);
  while not eof(file) {
    line = readLine(file);
    process(line);
  };
  closeFile(file);
};
```

## 下一步

具体的原语实现在后续页面详述。
