#### Using scala-parser-combinator

Define your parser by extending JavaTokenParser or similar and supply the parsing literals -  
```scala
class MyParser extends JavaTokenParser { //take implemented parsers and combinators     
    def isYes: Parser[Boolean] = //define literal parsing grammar    
            "is" | "isNot" ^^ { // define combination of literals from grammar    
                  case "is" => true // generate result based on the parsed literal    
                  case "isNot" => false    
       }  
      ...
  ```
List of symbols with meaning (They are methods from Parser classes)  
```scala
~ // eg. x~"is", x~rep("is", "isNot"), combine and match expression ie. x found with is or isNot
~> // eg. "is"~>x, drops "is"(left side) and gives x
<~ // eg. x<~"not", reverse of above
| // eg. x | y, x or y
^^ { } // eg. isYes ^^ { case x => print(x) }, execute and output using function {} after parsing 'isYes'
```  
Parse your string by calling parse method
```scala
val parser = new MyParser
parser.parseAll(parser.isYes, "is")
```
Access result of parsing using cases
```scala
...parseAll(...) match {
 case Success(result, _) => print (result) // do something with parsing result
 case Failure(errmsg, _) => print (errmsg) // do something with error
 case Error(errmsg, _) => print (errmsg)
}
```
##### Building smaller parsers 
Individual expression types have their respective context free grammar  
arithmetic expression eg. a + b, ArithParser    
logical expression eg. a && b, LogicParser    
conditional expression eg. a = b,  CondParser  
then  
LogCondParser and LogCondArithParser  

##### Giving a context to
We need to have context applied to the expression evaluation for supplying configuration and data to the program.
For example, abc + 1 == 2 evaluates to true where abc is a key inside map ('abc' -> 1)  
Simple design would be   
```scala
Context[Config, Data] // a Context trait with configuration and data
MyParser with Context // now, Context methods to access config and data are available for parser
ConcreteParser extends MyParser // generate concrete parser with concrete configuration and data 
```

See tests inside test/scala/perself/expeval  
ArithParseContextTest <- for arithmetic expression parsing eg. a + b * 100 * (c/10)
LogCondParserContextTest  <- for logical conditional expression parsing eg. (a>b) && (c==1)
LogCondParserArithContextTest <- for logical conditional arithmatic expressing parsing eg. ((a+b)>(10*a)) && (a=='a')

 
