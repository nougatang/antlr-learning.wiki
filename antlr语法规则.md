**大多数都是直接翻译的官方文档[github.com/antlr](https://github.com/antlr/antlr4/blob/master/doc/index.md)**
# 词法（grammar lexicon）

## 标识符（identifiers）
**符号**名称（token name）总是使用大写字母开头，**分词器**规则（lexer rules）被定义为大写字母，**解析器**规则（parser rule）名字总是以小写字母开头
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

# 语法结构（grammar structure）

语法中必须有语法声明，然后是规则列表，通常的形式是
```
grammar Name;//1
options {...}
import ... ;
 	
tokens {...}
channels {...} // lexer only
@actionName {...}
 	 
rule1 // parser and lexer rules, possibly intermingled
...
ruleN
```
第1行的*grammar*的名称必须和文件名一致，所以这里的文件是*Name.g4*，规则的基本形式
```
ruleName : alternative1 | ... | alternativeN ;
```
**解析规则**的名字必须以**小写字母**开头，**分词规则**的名字必须以大写字母开头。

以*parser*为*grammar*的前缀修饰表示只允许解析器的规则
```
parser grammar Name;
```
*lexer*同理
```
lexer grammar Name;
```
自定义的*通道*（channel）只允许lexer的语法。
```
channels {
  WHITESPACE_CHANNEL,
  COMMENTS_CHANNEL
}
```
这些通道可以像分词规则中的枚举一样地被使用
```
WS : [ \r\t\n]+ -> channel(WHITESPACE_CHANNEL) ;
```
## 语法导入（grammar import）
- 语法导入可以让我们把一个语法按逻辑拆分成可重用的快，antlr的导入语法和面向对象编程的语法十分相似，一个语法从导入的语法继承所有的规则，标志符和被命名的动作,在“主语法”中的规则会覆盖从导入语法继承来的规则。

- 如果导入的两个语法有相同的规则，那么会按照导入顺序优先选择前面导入的语法中的规则。

- 不是所有的规则都可以从其他语法中导入
  - lexer语法可以导入lexer，parser可以导入parser
  - 没加任何前缀的可以导入lexer和parser

## 标识符部分（token section）
基本形式
```
tokens { Token1, ..., TokenN }
```
大多时候，标识符部分是通过**动作**来定义在语法中的**标识符类型**
```
// explicitly define keyword token types to avoid implicit definition warnings
tokens { BEGIN, END, IF, THEN, WHILE }
 
@lexer::members { // keywords map used in lexer to assign token types
Map<String,Integer> keywords = new HashMap<String,Integer>() {{
	put("begin", KeywordsParser.BEGIN);
	put("end", KeywordsParser.END);
	...
}};
}
```
标志服部分其实只是定义了一个标识的集合再加入到整体的集合中。
```
$ cat Tok.g4
grammar Tok;
tokens { A, B, C }
a : X ;
$ antlr4 Tok.g4
warning(125): Tok.g4:3:4: implicit definition of token X in parser
$ cat Tok.tokens
A=1
B=2
C=3
X=4
```
## 语法级的动作（Actions at the Grammar Level）
adding...

# 解析器规则（parser rule）
解析器是由一系列的解析规则组成的，大多数基本的规则都只是一个规则名后面加上一个多变的语句和一个分号
```
/** Javadoc comment can precede rule */
retstat : 'return' expr ';' ;
```
规则的选项也可以被*‘|’*分开
```
operator:
 	stat: retstat
 	| 'break' ';'
 	| 'continue' ';'
 	;
```
规则同样可以为空。

## 选择标签（alternative label）


