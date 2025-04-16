# Introduction

Several fields contain expressions need to be computed in runtime. For instance, indicator conditions, formulas, and validations. Here go some examples:

**ADD EXAMPLES HERE!**

# Xtext grammar for formulas

``` ruby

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
enum BINARY_NUMERIC_FUNCTION: roundup="roundUp" |
rounddown="roundDown" | round="round" 
| countif="countIf" ; 
enum STATISTICAL_FUNCTION: minimum="min" 
| maximum="max" | sum="sum" | mean="avg" 
| mode="mode" | median="median";
enum SURVEYTYPE: multi="multi" | single="single" ;
terminal BOOLEAN : ("true"|"false");
terminal DOUBLE: INT "." INT;


# Explanation of some functions:
#  - abs: https://support.google.com/docs/answer/3093459
#  - int: https://support.google.com/docs/answer/3093490
#  - roundUp: https://support.google.com/docs/answer/3093443
#  - roundDown: https://support.google.com/docs/answer/3093442 
#  - round: https://support.google.com/docs/answer/3093440
#  - countIf: https://support.google.com/docs/answer/3093480?hl=en-GB

```


<pre>
import { assign, map } from '<a href="https://www.npmjs.com/package/lodash" title="Lodash on npm">lodash</a>';

<a href="https://lodash.com/docs#assign" title="assign documentation">assign</a>({ 'a': 1 }, { 'b': 2 }, { 'c': 3 });
// → { 'a': 1, 'b': 2, 'c': 3 } 
<a href="https://lodash.com/docs#map" title="map documentation">map</a>([1, 2, 3], function(n) { return n * 3; });
// → [3, 6, 9] 
</pre>
