> 原文：[Error handling](https://lisperator.net/pltut/real-samples/error-handling)

# 错误处理

程序必须处理错误。λ 语言使用 catch/throw 风格。

## 基本用法

```lisp
catch("error", λ() {
  # 可能出错的代码
  throw("error", "Something went wrong");
  print("不会执行");
});
```

## 实现

```lisp
throw = λ(){ halt(); }; # 默认处理器

catch = λ(tag, func){
  CallCC(λ(k){
    let (old_throw = throw, result) {
      throw = λ(t, value) {
        throw = old_throw;
        if t == tag then k(value)
        else throw(t, value);
      };
      result = func();
      throw = old_throw;
      result;
    };
  });
};
```

## 实际应用

```lisp
divide = λ(a, b) {
  if b == 0 then throw("math", "Division by zero")
  else a / b;
};

process = λ(x, y) {
  catch("math", λ() {
    result = divide(x, y);
    print("Result: " + result);
  });
};

# 测试
process(10, 2);   # Result: 5
process(10, 0);   # 捕获异常，无输出
```

## 嵌套 catch

```lisp
catch("io", λ() {
  catch("math", λ() {
    readFile("missing.txt");  # io 错误
    divide(10, 0);            # math 错误
  });
});
```

错误会冒泡到最近匹配的处理器。

## 原语错误

```javascript
globalEnv.def("readFile", function(k, filename) {
  fs.readFile(filename, 'utf8', function(err, data) {
    if (err) {
      // 触发 io 错误
      var io_throw = globalEnv.get("throw");
      Execute(io_throw, [k, "io", err.message]);
    } else {
      k(data);
    }
  });
});
```

## finally 等效

```lisp
withResource = λ(resource, func) {
  catch("cleanup", λ() {
    result = func(resource);
    close(resource);
    result;
  });
};
```

## 总结

λ 语言的 catch/throw 提供了结构化的错误处理机制，比原始回调更优雅。
