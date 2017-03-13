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
### Additional Resources for further study  
Excellent and Highly recommended thesis for Scala developers from the world of Java Design Patterns.  
[Paper: SCALA & DESIGN PATTERNS (EXPLORING LANGUAGE EXPRESSIVITY)](Excellent and Highly recommended thesis for Scala developers from the world of Java Design Patterns.  https://www.scala-lang.org/old/sites/default/files/FrederikThesis.pdf)

***
Detailed explanation 

#### Cake  
Inheritance breaks encapsulation so try using object composition over class inheritance.   
Using self types (e.g. self: MyClass => ) for not directly inheriting interface behaviors ( / traits).  
```  
trait A{} 
trait B{
  self: A => // this: A <- also works
} 
trait C{
  self: B =>
}
(new A with B with C)
```  

#### Dynamic Scope
Dynamic scoping makes variables available based on the nesting of function calls at runtime.  
Implement using inner class method   
```  
case class A(val a: String) {
  var aa: String = _  
  def printA = print ( “A.a = “ + a)
  class B(val b: String) {
    def printB = { printA; print (“B.b =” + b) }
  }
}
…
val x = A(“A)
val xb = new x.B(“B)
xb.printB
x.aa = “ABC”
xb.printB // <- this has access to the updated state of A
```  

Implicit parameter  
```
case class A(var a: Int)  
def callAB()(implicit a: A) { print (a.a) }  
implicit var objA = A(1000)  
callAB()  
objA.a = 9999  
callAB()
```  

ThreadLocal method    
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

#### Utility Belt  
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

#### Pimp My Library  
There's a fundamental difference between your own code and libraries of other people: You can change or extend your own code, but if you want to use some other libraries you have to take them as they are.  
```
class ListExtensions[A](xs: List[A]) {
  def headOr(f: => A): A = xs match {
    case h :: _ => h
    case Nil    => f
  }
}

object Implicits {
  implicit def listExtensions[A](xs: List[A]) = new ListExtension(xs)
}

Import Implicits._
List(1,2,3,4,5).headOr(-1)

val xs: List[Int] = List()
xs.headOr(-1)
```  

More example code ….  
```
// straight implementation
class X(x: Int) {
  var y: Int = _
  var z: Int = _
  def printX = print (x + “, “ + y + “, “ + z)
}
//type specific change
class XA(xa: X) {
  def changeY(num: Int) = {
    xa.y += num
  }
}
object Implicits {
 implicit def xa(xa: X) = new XA(xa)
}
val x = new X(0)
x.printX
x.changeY(100)
x.printX
```

Implement with generic type class
```
class X(x: Int) {
 var y: Int = _
 var z: Int = _

 def printX = print (x + ", " + y + "," + z)
}
// create pimp of pimp
class XA[T](xa: T) {
   def changeY(f: (T) => Unit) = {
     f(xa)
   }
 }
// define your implicit as an instance
object Implicits {
  implicit def xa[T](xa: T) = new XA(xa)
}
// import
import Implicits._

val x = new X(1)
x.printX
x.changeY( (x)=>{ x.y += 10 } )
x.printX
```  

#### Duck Typing Done Right  
When I see a bird that walks like a duck and swims like a duck and quacks like a duck, I call that bird a duck.
```  
object Structurals {  
  type MyType = { def method1 }  
}  
Import Structurals._
def myFunc( obj: MyType ) = {
  obj.method1
}
class X { 
  def method1 = print (“method1”)
  def method2 = print (“method2”)
}
myFunc(  new X )
```  

More complex types …  
```
object Structurals {
  type Row = List[Int]
  def Row(xs: Int*) = List(xs: _*)
   
  type Matrix = List[Row]
  def Matrix(xs: Row*) = List(xs: _*)
}
Import Structurals._
val m = Matrix( Row(1,2,3), Row(4,5), Row(6,7) )
println (m)
print (m.getClass)
```  

#### Memoization  
In memoization, the results of a function are memoized--- recorded in a Map indexed by the function's argument(s).  
```  
// this only handles functions with a single argument.
 def  memo[X,R](f: X=>R)={
   // a WeakHashMap will release cache members if memory tightens
   val cache=new scala.collection.mutable.WeakHashMap[X,R];
   {(x:X) => cache.getOrElseUpdate(x,f(x));}
 }
 
  // function to be memoized     
  def f(i:Int)={println("called f with "+i); i*2+1 }
   
  // this needs to be a function; if it were a method (with def)
  // it would point to--- rather than evaluate--- the memo call.
  val g=memo(f);
 
  for (j <- 1 to 3){
    println(g(j));
  }
  for (j <- 1 to 3){
    // f will no be called by these invocations of g
    println(g(j));
  }
```  

#### Loan  
Ensures that a resource is deterministically disposed of once it goes out of scope.  
```
class Resource(val cn: String) {
  override def toString = cn
  def dispose = println (“R-“ + cn + “ disposed”)
}
def getResource = new Resource(“R”)
def useResource(r: Resource) = { print (“Using R-“ + r.cn); print (r) }

// everywhere in java
var r: Resource = null
try {
 r = getResource
} finally {
  r.dispose
}

// using LOAN
def use[T, R <: Resource](r: R)(f: R => T): T = 
  try {    f(r)  } finally { r.dispose }
…
use(getResource)(r=>useResource(r))

// further generalizing
def withResource[T] (f: Resource => T): T = {
  val r = getResource
  try { f (r) } finally { r.dispose  }
}
…
withResource(r => useResource (r)) // even better
```  
