> 原文：[catDir](https://lisperator.net/pltut/real-samples/catdir)

# catDir 示例

实现一个类似 `cat` 命令的函数，打印目录下所有文件的内容。

## λ 语言实现

```lisp
catDir = λ(dir) {
  files = readDir(dir);
  forEach(files, λ(file) {
    path = dir + "/" + file;
    if isFile(path) {
      println("=== " + file + " ===");
      content = readFile(path);
      println(content);
    };
  });
};

# 使用
catDir("/home/user/docs");
```

## 关键点

1. `readDir` 返回文件名列表
2. `isFile` 检查是否为文件（非目录）
3. `readFile` 异步读取文件内容
4. 延续让异步代码看起来像同步

## JavaScript 原语

```javascript
globalEnv.def("readDir", function(k, dir) {
  fs.readdir(dir, function(err, files) {
    if (err) {
      console.error("Error reading directory:", err);
      k([]);
    } else {
      k(files);
    }
  });
});

globalEnv.def("isFile", function(k, path) {
  fs.stat(path, function(err, stats) {
    if (err) k(false);
    else k(stats.isFile());
  });
});
```

## 好处

使用 λ 语言的好处：
- 代码简洁易懂
- 异步操作不用嵌套回调
- 错误处理一致
