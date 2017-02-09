### Creational    
None
### Structural    
1. Cake
2. Dynamic Scope 
3. Utility belt 
4. Reactive Abstractions
5. Pimp my library
6. Duck typing done right
7. Memorization    

### Behavioral    
1. Loan  


***
Detailed explanation 

#### Cake  
Inheritance breaks encapsulation so try using object composition over class inheritance.   
Using self types (e.g. self: MyClass => ) for not directly inheriting interface behaviors ( / traits).  

`trait A{}  `  
`trait B{  `  
  `self: A => // this: A <- also works  `  
`}   `  
`trait C{  `  
  `self: B =>  `  
`}  `  
`(new A with B with C)`  


#### Dynamic Scope
Dynamic scoping makes variables available based on the nesting of function calls at runtime.  
Implement using inner class method   
`case class A(val a: String) {`  
`  var aa: String = _  `  
`  def printA = print ( "A.a = " + a)`  
`  class B(val b: String) {`  
`    def printB = { printA; print ("B.b =" + b) }`  
`  }`   
`}`  
`…`  
`val x = A("A")`  
`val xb = new x.B("B")`  
`xb.printB`  
`x.aa = "ABC"`  
`xb.printB // <- this has access to the updated state of A`   

##### Implicit parameter
```
case class A(var a: Int)  
def callAB()(implicit a: A) { print (a.a) }  
implicit var objA = A(1000)  
callAB()  
objA.a = 9999  
callAB()
```  

##### ThreadLocal method  
```
class DynamicVariable[A]
{
    private val tl = new ThreadLocal
    def get : A = tl.get().asInstanceOf[A]
    def withValue[B](x : A)(f : => B) : B = {
        val old = get
        try {
            tl.set(x)
            f
        } finally {
            tl.set(old)
        }
    }
}
```  

#### UTILITY BELT  
Lightweight crosscutting resource sharing. Define traits pertaining to specific functionality, create functionality at runtime and use them using implicit (dynamic scopping).  
```  
trait A { def a }  
trait B { def b }  
trait C { def c }  

def callA()(implicit x: A) { x.a }  
def callAB()(implicit x: B with A) { x.a; x.b }  
def callABC()(implicit x: C with B with A) { x.a; x.b; x.c }  
 
implicit val x = new C with B with A {  
  override def a = print (“a”)  
  override def b = print (“b”)  
  override def c = print (“c”)  
}  

callA()  
callAB()  
callABC()  
```  



