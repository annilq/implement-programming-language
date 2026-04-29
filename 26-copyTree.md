> 原文：[copyTree parallel](https://lisperator.net/pltut/real-samples/copyTree)

# copyTree 并行版

递归复制目录树，使用并行处理加速。

## 实现

```lisp
copyTreeParallel = λ(src, dest) {
  if isFile(src) {
    copyFile(src, dest);
  } else {
    mkdir(dest);
    files = readDir(src);
    # 并行处理每个文件
    parallel(map(files, λ(file) {
      λ() {
        srcPath = src + "/" + file;
        destPath = dest + "/" + file;
        copyTreeParallel(srcPath, destPath);
      };
    }));
  };
};

parallel = λ(tasks) {
  results = [];
  wait = λ(i) {
    if i < length(tasks) {
      results[i] = tasks[i]();
      wait(i + 1);
    };
  };
  wait(0);
  results;
};
```

## 实际并行

真正的并行需要原语支持：

```javascript
globalEnv.def("parallel", function(k, tasks) {
  var results = new Array(tasks.length);
  var pending = tasks.length;

  tasks.forEach(function(task, i) {
    Execute(task, [function(result) {
      results[i] = result;
      if (--pending === 0) {
        k(results);
      }
    }]);
  });
});
```

## 对比

| 版本 | 时间 | 复杂度 |
|------|------|--------|
| 顺序 | 慢 | 简单 |
| 并行 | 快 | 中等 |

并行版同时启动所有子任务，等待全部完成。
