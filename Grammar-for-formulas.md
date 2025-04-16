# Introduction

Several fields contain expressions need to be computed in runtime. For instance, indicator conditions, formulas, and validations. Here go some examples:

**ADD EXAMPLES HERE!**

# Xtext grammar for formulas

``` ruby
\begin{lstlisting}[language=Xtext, caption= ESGA grammar V3, backgroundcolor = \color{xtextgray}]

Formula:
	statement=Statement
;

UnaryNumeric:
	unary_numeric_function=UNARY_NUMERIC_FUNCTION
	"(" expression=Expression ")"
;

BinaryNumeric:
	binary_numeric_function=BINARY_NUMERIC_FUNCTION
	"(" expressionl=Expression "," (INT | STRING) ")"
;

Statistical:
	statistical_function=STATISTICAL_FUNCTION
	"(" "["referenceIndicator=[Indicator]"]" ")"
 	//Constraint: only direct indicators should be used
;

Statement:
	expression=Expression | if_statement=If_statement
;

If_statement:
	"IF" expression=Expression "THEN" thenStatement=Statement
	(=>"ELSE" elseStatement=Statement)?
;

Expression:
	simpleExpressionl=Simple_expression ( ("=" | "<>" | "<" | "<=" | ">" | ">=" | "==") 
	simpleExpressionr=Simple_expression)?
;

Simple_expression:
	terml=Term ((("+" | "-") | "OR") termr=Term)*
;

Term:
	factorl=Factor ((("*" | "/") | "AND") factorr=Factor)*
;

Factor:
	basel=Base ("^" baser=Base)?
;

Base:
	( "(" expression=Expression ")" | "["referenceIndicator=[Indicator] "]" | 
	statistic=Statistical | unarynumeric=UnaryNumeric |
	binarynumeric=BinaryNumeric | BOOLEAN | STRING | INT | DOUBLE )
    // We should add a constraint so that statistical functions cannot be used in conditions of validation rules
    // In formulas indicators should not reference themselves
;

enum UNARY_NUMERIC_FUNCTION: absolute="abs" | int="int" ;
//abs explanation: https://support.google.com/docs/answer/3093459 , int explanation: https://support.google.com/docs/answer/3093490
enum BINARY_NUMERIC_FUNCTION: roundup="roundUp" |
rounddown="roundDown" | round="round" 
| countif="countIf" ; 
// Round up explanation: https://support.google.com/docs/answer/3093443 , round down: https://support.google.com/docs/answer/3093442 , round: https://support.google.com/docs/answer/3093440, countIf: https://support.google.com/docs/answer/3093480?hl=en-GB

enum STATISTICAL_FUNCTION: minimum="min" 
| maximum="max" | sum="sum" | mean="avg" 
| mode="mode" | median="median";
enum SURVEYTYPE: multi="multi" | single="single" ;
terminal BOOLEAN : ("true"|"false");
terminal DOUBLE: INT "." INT;

\end{lstlisting}
```