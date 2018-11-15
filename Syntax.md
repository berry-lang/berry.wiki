Berry的语法类似Lua，为了减少体积，我们特意使用简短的关键字。作为一款精简的脚本语言，Berry也十分易于掌握。

Berry源文件通常是扩展名为".be"的纯文本文件，目前Berry还不支持REPL。

# Basic Concepts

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

| PREC |          OPERATOR           | DESCRIPTION              | ASSOCIATES |
| :--: | :-------------------------: | ------------------------ | ---------- |
|  1   |            `()`             | Brackets                 | -          |
|  2   |        `()` `[]` `.`        | Call, Index, Field       | Left       |
|  3   |           `-` `!`           | Negate, Not              | Right      |
|  4   |         `*` `/` `%`         | Multiply, Divide, Modulo | Left       |
|  5   |           `+` `-`           | Add, Subtract            | Left       |
|  6   | `<` `<=` `==` `!=` `>` `>=` | Relational Operator      | Left       |
|  7   |            `&&`             | Logical and              | Left       |
|  8   |            `||`             | Logical or               | Left       |
|  9   |             `=`             | Assignment               | Right      |

# Syntax

## Type and Values

### 类型

Berry支持的**类型**有：nil, integer, real, bool, string, closure, native function, class, instance, list和map几种。

**字面量**（literal）用于表达源代码中的固定值。字面量可能为整数、浮点数、boolean、string和boolean等类型。例如数字`3`就是一个整型字面量。

#### nil

nil表示该对象的值为一个空值。

#### Integer

整数类型是一个有符号整形量，其具体长度依赖实现。通常在32位环境下，整形为32位的有符号数。

#### Real

浮点类型的实现也根据实现来决定，通常会使用C语言的`double`类型来实现浮点，但是在某些时候为了省内存会使用`float`实现。

#### Boolean

Boolean取值为`true`或`false`，它通常在逻辑运算时使用。

#### String

字符串类型用于表示一串字符。Berry中可以使用一对单引号或者双引号引用一段字符来表示字符串，这两种字符串没有任何区别。

#### Closure

Berry的函数通常表现为一个闭包，闭包是在运行时生成的对象。简单而言，你可以像在C语言中使用函数那样使用闭包。

#### Native Function

原生函数即使用C语言实现的函数，实际上在实现上它依然是一种闭包。对于Berry代码和用户而言，Berry Closure和Native Function并无区别。

#### Class

#### Instance

#### List

#### Map

