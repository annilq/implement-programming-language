> 原文：[In fairness to Node](https://lisperator.net/pltut/real-samples/in-fairness-to-node)

# 为 Node 说句公道话

虽然我们批评了 JavaScript 的回调地狱，但 Node.js 本身有其设计理由。

## Node 的设计哲学

Node.js 采用异步非阻塞 I/O 是为了：

1. 高并发：单线程处理大量连接
2. 不阻塞：I/O 操作不会冻结整个程序
3. 性能：适合 I/O 密集型应用

## 回调的问题

传统 Node 代码：

```javascript
fs.readFile('file1.txt', function(err1, data1) {
  if (err1) return handleError(err1);
  fs.readFile('file2.txt', function(err2, data2) {
    if (err2) return handleError(err2);
    // 嵌套地狱...
  });
});
```

## 解决方案

Node 社区有多种解决方案：

### Promise

```javascript
readFile('file1.txt')
  .then(data1 => readFile('file2.txt'))
  .then(data2 => processData(data2))
  .catch(err => handleError(err));
```

### async/await

```javascript
async function process() {
  const data1 = await readFile('file1.txt');
  const data2 = await readFile('file2.txt');
  return processData(data1, data2);
}
```

### 我们的 λ 语言

```lisp
data1 = readFile("file1.txt");
data2 = readFile("file2.txt");
processData(data1, data2);
```

## λ 语言的优势

- 无需学习新语法（async/await）
- 无需 Promise 包装
- 延续天然支持异步
- 代码看起来像同步

## 结论

Node.js 的设计有其道理，但编程语言层面可以有更好的抽象。
