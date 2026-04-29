> 原文：[Wrapping up](https://lisperator.net/pltut/wrapping-up)

# 总结

我们完成了一个小型编程语言的实现，涵盖：

- 解析器：将源码转换为 AST
- 解释器：直接执行 AST
- CPS 求值器：支持无限递归的解释器
- 编译器：将 AST 编译为 JavaScript

## 我们学到了什么

1. 解析器不是黑魔法——递归下降解析器易于理解和编写
2. 解释器本质上是 AST 的遍历和求值
3. 延续传递风格解决递归栈溢出问题
4. 编译器可以生成高效的目标代码

## 为什么 Lisp 好

Lisp 的核心优势：

- 语法简单——一切皆为列表
- 代码即数据——宏的威力
- 无分隔语法——易于扩展

我们的 λ 语言牺牲了语法简洁性，获得了更熟悉的语法。

## 下一步

可以继续改进：

- 添加类型系统
- 支持更多原语
- 生成更高效的代码
- 添加调试支持

## 资源

- [Structure and Interpretation of Computer Programs](https://mitpress.mit.edu/books/structure-and-interpretation-computer-programs)
- [Lisp in Small Pieces](http://www-spi.lip6.fr/~queinnec/WWW/LiSP.html)
- [Essentials of Programming Languages](https://mitpress.mit.edu/books/essentials-programming-languages)

## 致谢

感谢 Marijn Haverbeke 的 parse-js 库启发了我的解析器实现。

## 代码下载

所有代码可从 GitHub 获取，运行示例需要 NodeJS。

## 联系方式

问题和反馈欢迎发送邮件给作者 Mihai Bazon。
