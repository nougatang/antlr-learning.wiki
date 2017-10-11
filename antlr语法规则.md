# 词法（grammar lexicon）

## 标识符（identifiers）
**符号**名称（token name）总是使用大写字母开头，**分词器**规则（lexer rules）被定义为大写字母，**分析器**规则（parser rule）名字总是以小写字母开头
```
ID, LPAREN, RIGHT_CURLY // token names/lexer rules
expr, simpleDeclarator, d2, header_file // parser rule names
```
规则*NameChar*定义了一个有效的字符串
```
fragment
NameChar
   : NameStartChar
   | '0'..'9'
   | '_'
   | '\u00B7'
   | '\u0300'..'\u036F'
   | '\u203F'..'\u2040'
   ;
```
## 常量（literals）
antlr常量也可以包含特殊字符，比如说antlr并没有区分字符串和字符，所有的字符串常量都是使用的单引号来表示的，比如 ’;’ , ’if’ , ’>=’ ,
 和 ’\’ ，常量里面从不包含正则表达式。

常量可以使用unicode编码 ’/uXXXX’ 。

antlr常量也可以包含特殊字符，比如说 ’\n’ , ’\r’ , ’\t’ , ’\b’ , ’\f’。

## 动作（action）
动作是被写在目标语言中的**代码块**（code blocks），你可以在语法的几个地方使用动作，但是他的句法总是相同的：被花括号"}"包裹的任意字符串。

## 关键字（keyword）
这里列出了antlr语法的保留词
```
import, fragment, lexer, parser, grammar, returns,
locals, throws, catch, finally, mode, options, tokens
```
尽管*rule*不是关键字，但是不要使用*rule*作为规则名，进一步说，不要使用任何目标语言的关键字作为一个符号，标签或者规则名


