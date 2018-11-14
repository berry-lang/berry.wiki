Berry的语法类似Lua，为了减少体积，我们特意使用简短的关键字。作为一款精简的脚本语言，Berry也十分易于掌握。

Berry源文件通常是扩展名为".be"的纯文本文件，目前Berry还不支持REPL。

# Syntax

## 注释

Berry支持单行注释和块注释。单行注释以字符'`#`'开头，到换行符结束；多行注释以串'`#-`'开头，到'`-#`'结束。例如：

```
# this is a line comment
#- this is a
   block comment
-#
```

像C语言一样，多行注释不支持嵌套，例如下面的情况：

```
#- some comments -# ... -#
```

解析器将在第一个'`-#`'处终止注释的解析。

## 数值

Berry支持的数值字面量有整数和浮点数两种：

``` ruby
40 # integer
3.14 # real
1.1e-6 # real
```

## 标识符

标识符是指那些以字母或下划线开头，然后跟随若干字母、数字或者下划线的单词。和大部分语言一样，Berry是大小写敏感的。

```
a
TestVariable
Test_Var
_init
baseClass
```

## 关键字

Berry保留以下token用作关键字：

```ruby
if elif else while for def end
class break continue return
true false nil var do self
```

`self`实际上并不是在词法分析的时候就识别的，它只是方法隐式的第一个参数而已。你可以在其他地方任意使用`self`这个标识符。

## 语句

语句分为表达式语句，`if`语句，`while`语句，`for`语句，函数定义语句和类定义语句几种。

一条表达式语句可能是一次赋值运算或者函数调用。

```ruby
a = 1 # assignment statement
print(a) # call atatement
```

除了单行注释以外，换行符（`\r`, `\n`）只是被认为是一个空白字符，所以语句可以折行书写。

实际上多个语句置于一行也不会有什么问题，但是当出现一些情况时，原本的两个语句会被错误的解析为一条语句。

```ruby
a = 1 +
	func()   # wrap line
b = 1 c = 2 # multiple statements in the same line
a = c
(b) = 1 # be regarded as a function call
```

以下方法可以解决歧义：

* 赋值号左边不要使用括号，而是只是用简单表达式。
* 使用''`;`'符号显式地分隔语句。

## 块

块是若干语句的集合。块出现在控制语句、函数或方法体中。例如：

```ruby
if (isOpen)
    close()
end
```

## 运算符

