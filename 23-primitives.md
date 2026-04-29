> 原文：[Primitives](https://lisperator.net/pltut/real-samples/primitives)

# 原语函数

为了让 λ 语言实用，我们需要提供原语函数来与外界交互。

## 基本原语

```javascript
// 全局环境
var globalEnv = new Environment();

// 输出
globalEnv.def("print", function(k, x) {
  console.log(x);
  k(false);
});

globalEnv.def("println", function(k, x) {
  console.log(x);
  k(false);
});

// 类型检查
globalEnv.def("isNumber", function(k, x) {
  k(typeof x === 'number');
});

globalEnv.def("isString", function(k, x) {
  k(typeof x === 'string');
});

globalEnv.def("isArray", function(k, x) {
  k(Array.isArray(x));
});

// 数组操作
globalEnv.def("length", function(k, x) {
  k(x.length);
});

globalEnv.def("get", function(k, arr, i) {
  k(arr[i]);
});

globalEnv.def("push", function(k, arr, x) {
  arr.push(x);
  k(arr);
});
```

## 数学原语

```javascript
globalEnv.def("add", function(k, a, b) { k(a + b); });
globalEnv.def("sub", function(k, a, b) { k(a - b); });
globalEnv.def("mul", function(k, a, b) { k(a * b); });
globalEnv.def("div", function(k, a, b) { k(a / b); });
globalEnv.def("mod", function(k, a, b) { k(a % b); });

globalEnv.def("floor", function(k, x) { k(Math.floor(x)); });
globalEnv.def("ceil", function(k, x) { k(Math.ceil(x)); });
globalEnv.def("sqrt", function(k, x) { k(Math.sqrt(x)); });
```

## 字符串原语

```javascript
globalEnv.def("concat", function(k, a, b) {
  k(a + b);
});

globalEnv.def("split", function(k, s, sep) {
  k(s.split(sep));
});

globalEnv.def("join", function(k, arr, sep) {
  k(arr.join(sep));
});
```

## 异步原语

```javascript
globalEnv.def("setTimeout", function(k, ms) {
  setTimeout(function() {
    Execute(k, [false]);
  }, ms);
});

globalEnv.def("readFile", function(k, filename) {
  fs.readFile(filename, 'utf8', function(err, data) {
    if (err) k(false);
    else k(data);
  });
});

globalEnv.def("writeFile", function(k, filename, data) {
  fs.writeFile(filename, data, function(err) {
    k(!err);
  });
});
```

## 使用示例

```lisp
# 打印数组长度
arr = [1, 2, 3, 4, 5];
println(length(arr));  # 5

# 字符串处理
s = "hello,world";
parts = split(s, ",");
println(parts);  # ["hello", "world"]

# 异步读取文件
content = readFile("test.txt");
println(content);
```
