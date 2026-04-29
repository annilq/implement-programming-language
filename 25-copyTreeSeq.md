> 原文：[copyTree sequential](https://lisperator.net/pltut/real-samples/copyTreeSeq)

# copyTree 顺序版

递归复制目录树，使用顺序处理。

## 实现

```lisp
copyTree = λ(src, dest) {
  if isFile(src) {
    # 文件：直接复制
    copyFile(src, dest);
  } else {
    # 目录：递归处理
    mkdir(dest);
    files = readDir(src);
    forEach(files, λ(file) {
      srcPath = src + "/" + file;
      destPath = dest + "/" + file;
      copyTree(srcPath, destPath);
    });
  };
};

copyFile = λ(src, dest) {
  data = readFile(src);
  writeFile(dest, data);
};
```

## 特点

- 顺序处理：一个文件处理完再处理下一个
- 简单直接：逻辑清晰
- 缺点：大目录时较慢

## 原语

```javascript
globalEnv.def("mkdir", function(k, dir) {
  fs.mkdir(dir, { recursive: true }, function(err) {
    k(!err);
  });
});

globalEnv.def("copyFile", function(k, src, dest) {
  fs.copyFile(src, dest, function(err) {
    k(!err);
  });
});
```
