**大多数都是直接翻译的官方文档[github.com/antlr](https://github.com/antlr/antlr4/blob/master/doc/index.md)，如若有不达意或重要部分遗漏之处望指出**
[toc]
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
规则的选项也可以被‘|’分开
```
operator:
 	stat: retstat
 	| 'break' ';'
 	| 'continue' ';'
 	;
```
规则同样可以为空。

## 选择标签（alternative label）
antlr可以为精确地事件方法提供标签选择规则，我们可以通过在规则的选项的末尾加上‘# label-name’来得到更精确的**解析树**（parser-tree）监听事件，**所有的规则选项都必须被标记**
```
stat: 'return' e ';'  # Return
 	| 'break' ';' # Break
 	;
e : e '*' e # Mul
  | e '+' e # Add
  | INT # Int
  ;
```
选项标签不必在一行的末尾，‘#’号也后面也不必有空格，antlr为每一个标签都生成了一个规则上下文的类定义，这是一个antlr生成的监听器
```
public interface AListener extends ParseTreeListener {
 	void enterReturn(AParser.ReturnContext ctx);
 	void exitReturn(AParser.ReturnContext ctx);
 	void enterBreak(AParser.BreakContext ctx);
 	void exitBreak(AParser.BreakContext ctx);
 	void enterMult(AParser.MultContext ctx);
 	void exitMult(AParser.MultContext ctx);
 	void enterAdd(AParser.AddContext ctx);
 	void exitAdd(AParser.AddContext ctx);
 	void enterInt(AParser.IntContext ctx);
 	void exitInt(AParser.IntContext ctx);
}
```
每一个标签选项都关联了进入和退出的方法，这些方法的选项是用来指定选项的。

你可以在多个选项中重用相同的标签表示这个解析树的节点应该触发相同的事件:
```
e : e '*' e # BinaryOp
  | e '+' e # BinaryOp
  | INT # Int
  ;
```
antlr 会为规则*e*生成下面的代码：
```
 	void enterBinaryOp(AParser.BinaryOpContext ctx);
 	void exitBinaryOp(AParser.BinaryOpContext ctx);
 	void enterInt(AParser.IntContext ctx);
 	void exitInt(AParser.IntContext ctx);
```
如果选项的命名和规则的命名冲突了antlr会报错：
```
e : e '*' e # e
  | e '+' e # Stat
  | INT # Int
  ;
```
![命名冲突](https://github.com/nougatang/antlr-learning/blob/master/images/QQ%E6%88%AA%E5%9B%BE20171012144101.png)

## 规则上下文对象（rule context object）
antlr生成方法来关联规则上下文对象和每一个规则引用，对于这些只有单一规则引用的规则，antlr生成了没有参数的方法：
```
inc : e '++' ;
```
antlr生成了这样的上下文类：
```
public static class IncContext extends ParserRuleContext {
 	public EContext e() { ... } // return context object associated with e
 	...
}
```
antlr通用提供支持超过一个规则引用的上下文对象：
```
field : e '.' e ;
```
antlr生成了一个带有标志（index）的方法和一个可得到所有索引上下文对象的方法：
```
public static class FieldContext extends ParserRuleContext {
 	public EContext e(int i) { ... } // get ith e context
 	public List<EContext> e() { ... } // return ALL e contexts
 	...
}
```
如果我们有另一个规则*s*，它参照*field*，一个嵌入的动作由*field*来执行*e*的规则列表:
```
s : field
 	{
 	List<EContext> x = $field.ctx.e();
 	...
 	}
;
```
**监听器**或**访问者**可以做同样的事，给FieldContext 对象*f*一个指针，f.e()可以返回一个集合（List）。

## 规则元素标签（rule element label）

你可以使用‘+’标记规则的元素，这样可以他作为对象成员添加到上下文对象中：
```
stat: 'return' value=e ';' # Return
    | 'break' ';' # Break
    ;
```
这里的*value*是规则*e*的返回值的标签，因为*Return*选项标签，*value*标签变成了 *ReturnContext*类的域对象：
```
public static class ReturnContext extends StatContext {
 	public EContext value;
 	...
}
```
他可以方便的跟踪数字符号，你可以用+= “list label”操作，下面规则创可以匹配简单的数组：
```
array : '{' el+=INT (',' el+=INT)* '}' ;
```
antlr再这个规则上下文类中生成了一个域对象的集合：
```
public static class ArrayContext extends ParserRuleContext {
    public List<Token> el = new ArrayList<Token>();
    ...
}
```
这个标签集合对规则引用同样有用
```
elist : exprs+=e (',' exprs+=e)* ;
```
antlr生成了一个集合域来存储这些上下文对象
```
public static class ElistContext extends ParserRuleContext {
    public List<EContext> exprs = new ArrayList<EContext>();
    ...
}
```
## 规则元素（rule element）
规则元素指定解析器在给定时刻应该做的事情，就像编程语言中的语句一样，这个元素可以是**规则**，**符号**（token），**字符串常量**（比如：表达式，ID和‘return’）。这是规则元素完整的表（我们在之后会了解**动作**和**断言**的详细内容）：

语法 | 描述
---|---
T | （token）在当前输入位置匹配符号T
'literal' | 匹配当前输入位置的字符串
r | （rule）在当前输入位置匹配规则r
r [\<\<args\>\>] | 在当前输入位置匹配规则r，并传入参数
{\<\<action\>\>} | 在前面可选元素（alternative element）之后，下一个可选元素之前，执行对应的动作，执行动作的语法是遵循目标语言的语法，**回溯**（backtracking）时不执行此动作
{\<\<p\>\>} | 在解析极端进行语法评估和预测，如果预测失败则会抛出PredicateException。评估所用语法遵循目标语言的语法，当需要符号表（Symbol table）信息，来消除语法中多个可选项的歧义时，此预测功能，就显得极为重要，很有价值了
. | 通配符，匹配parser中的单个的符号（token），匹配lexer中的单个字符（character），匹配Tree Parser中单个子树（节点）

当你想要匹配除某一项以外的所有东西的时候，可以使用`~`操作符，`~INT`会匹配除INT以外的所有符号，`~(INT|ID)`会匹配INT和ID以外的所有符号

## 子规则（subrule）

一个规则可以包含多个可选被叫做**子规则**的块，一个子规则更像是一个被圆括号包含的没有名字的规则，在圆括号里子规则可以拥有一个或多个选项，子规则不能像规则一样定义本地属性和返回值，这里是四中子规则（x,y和z代表了语法片段）

语法 | 描述
--- | ---
![](https://github.com/nougatang/antlr-learning/blob/master/images/xyz.png?raw=true) | (x\|y\|z).匹配子规则中任意一个选项，比如：`returnType : (type\|'void');`
![](https://github.com/nougatang/antlr-learning/blob/master/images/xyz_opt.png) |  (x\|y\|z)?不匹配子规则中的任何选项，比如：`classDeclaration : 'class' ID (typeParameters)? ('extends' type)? ('implements' typeList)? classBody ;`
![](https://github.com/nougatang/antlr-learning/blob/master/images/xyz_star.png) | (x\|y\|z)*在子规则中匹配一个选项零次或多次，比如：`annotationName : ID('.' ID)*;`
![](https://github.com/nougatang/antlr-learning/blob/master/images/xyz_plus.png) | (x\|y\|z)+在子规则中匹配一个选项一次货多次，比如：`annotations : (annotation)+;`

你可以使用后缀修饰符`?,*,+`组成非贪婪**(nongreedy)**匹配。

简单的说，你可以在只有单一选择的子规则中省略圆括号，比如，`annotation+`和`ID+`与`(ID)+`作用一样，对标签同样有用，`ids+=INT+`包含`INT`集合。

## 捕捉异常（catching exception）

当在一个规则中发僧语法错误时，ANTLR可以捕捉异常，报告错误，试图恢复（可能耗费更多的符号），以及从规则返回，所有的规则都是被`try/catch/finally`声明包裹着的：
```
void r() throws RecognitionException {
 	try {
 		rule-body
 	}
 	catch (RecognitionException re) {
	 	_errHandler.reportError(this, re);
	 	_errHandler.recover(this, re);
 	}
 	finally {
		exitRule();
 	}
}
```
这里有一个完整的异常列表：

异常名 | 描述
--- | ---
RecognitionException | ANTLR 中所有异常的父类，他是RuntimeException的子类，这个异常记录了被输入的**识别器（recognize）**（分词器（lexer）或者解析器（parser）），这个规则的调用栈，和发生了什么错误。
NoViableAltException | 表示在解析器不能决定两个或多个路径在剩下的输入中，这个异常链可以知道错误发生时解析器的多个路径
LexerNoViableAltException | 这个异常和NoviableAltException一样，只是他是Lexer的
InputMismatchException | 当前的输入字符不能喝解析器预期的匹配
FailedPredicateException | 语义断言赋值失败...

## 规则元素定义（rule attribute definition）

一些和规则相关的**动作关联**（action-related）的语法元素应该警惕。规则可以有参数，返回值，和局部变量，这就像编程语言中的函数一样。ANTLR 收集了你在规则上下文对象中定义和存储的所有变量，这些变量通常被叫做**属性**（attributes），这里有通常属性定义可能的语法：
```
rulename[args] returns [retvals] locals [localvars]:...;
```
属性在`[...]`中被定义，他可以想其他变量一样被定义，这里有一个返回自己的参数的简单规则：
```
// Return the argument plus the integer value of the INT token
add[int x] returns [int result] : '+=' INT {$result = $x + $INT.int;} ;
```
参数，局部变量，返回值通常在目标的语言中有一些限制，`[...]`字符串伴随着前缀或后缀类型标记或者无类型标记的集合，他们是用逗号分隔的。他们可以有初始值，比如`[int x=32, float y]`但是别太疯狂因为我们正在手工地解析普通的文本。

adding...

## 规则开始和结束（start rules and eof）

一个开始的规则是最先被解析器约定的规则，他是被语言应用调用的规则程序，比如说，一个解析java代码的语言应用可以为一个叫做`parser`的`JavaParser`对象调用`parser.compilationUnit()`，所有的规则在语法中都可以像一个开始规则一样执行。

一个规则不必解析所有的输入，只需要解析能够解析的输入，比如说：思考下面的规则匹配一个，两个或三个字符
```
s : ID
  | ID '+'
  | ID '+' INT
  ;
```
在输入`a+3`时，`s`匹配第三个选项；在`a+b`时，他匹配第二个选项而忽略最后面的`b`字符；在`a b`时，他匹配第一个选项而忽略`b`字符，这个解析器不能完全消耗所有的输入因为规则`s`没有明确地制定匹配的结束。
在另一方面，可以定义整个输入文件应该参照预先定义的特殊符号`EOF`，如果没有，你可能会抓会你的脑袋想为什开始规则对任何输入都没有报错。这里是读取配置文件的一部分语法规则：
```
config : element*;//can "match" even with invalid input.
```
无效的输入会成为`config`立即返回不匹配任何输入而没有报错的原因，这里是配置的指定
```
file : element* EOF;// don't stop early. must match all input
```

