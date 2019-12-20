# What
记录程序构建过程中实现细节

# Detail
## JDK

### 多进程使用同一文件如何识别

使用`FileLxwock`可以实现多进程文件独占，但是仅限于使用该类，其他进程可以用其他方式修改文件。

### 关于内容是如何描述的

需要并发控制一段内容，那么关于内容在计算机程序中是如何描述的。

#### 词法分析的相关描述

- `Scanner`负责将数据源内容读取，解析成一个一个的`token`
- `Scanner`又将读取`token`的逻辑委托给`Tokenizer`(这部分有点骑虎难下的感觉)
- `Parser`又使用`Scanner`的输出，进行语法分析，弄成结构化语法数据结构
- `Parser`还会改变`Scanner`的`token`顺序，因为将需要保存一定的输出(这部分违背我的直觉)

## Third-Part Log Library

### 需要一个日志上下文，实时输出状态信息

- `log4j`中的`ThreadContext`只在封闭的线程起作用。
- 通过扩展`StrLookup`接口，添加一个`Lookup`实现自定义输出`token`。

