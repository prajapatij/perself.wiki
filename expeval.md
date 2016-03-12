Using scala-parser-combinator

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

