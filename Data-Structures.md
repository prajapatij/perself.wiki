### Data Structures
 It is a particular way of organizing data in a computer so that it can be used efficiently. In programming languages like Java / Scala they are mostly categorized and packaged collections APIs.  
#### Common Data Structures  
 1. Array  
 2. List  
 3. Set  
 3. Stack  
 4. Queue  
 5. Tree  
 6. Graph  
 7. Heap  
 8. Map  

Selection of any of the above data structures always depends on one or more of the following featured operations of the algorithm.  

- Traverseability  
- Searchability  
- Modifiability (INSERT, DELETE, UPDATE)  
- Sortability  
- Mergingability  

---  
#### References
[Scala Lang Collections Tutorial](http://docs.scala-lang.org/overviews/collections/introduction)  
[Twitter Scala School](https://twitter.github.io/scala_school/collections.html)  
[Data Structures for Machine Learning](https://www.kdnuggets.com/2018/01/data-structures-related-machine-learning-algorithms.html)  
[Big-O Cheat Sheet] (https://www.bigocheatsheet.com/)  
***
#### Scala
Below are some of the collection classes initialized with reference to above data structures.  
```
Array(1,2,3)
ArrayBuffer.empty[Int]
List(1,2,3)
ListBuffer.empty[Int]
Seq(1,2,3)
1 to 3 // Range(1,2,3)
Set(1,2,3)
Stack(1,2,3)
Queue(1,2,3)
TreeSet(1,2,3)
TreeMap(1->'a',2->'b',3->'c')
//Graph not available yet as collections
//Heap not available yet as collections
Map(1->'a', 2->'b', 3->'c')
HashMap.empty[Int, String]
```
Code displayed above uses mixture of mutable and immutable collections. In order to make them work we need to choose the correct package i.e. ` scala.collection.mutable or scala.collection.immutable `  

Example of featured operations with reference to above data structure operations.  
*Traverseability*
```
Array(1,2,3).foreach( entry => println(entry) )
Map(1->'a', 2->'b', 3->'c').foreach( entry => println (entry) )
for(entry <- 1 to 3) println( entry )
for(entry <- Map(1->'a', 2->'b', 3->'c')) println(entry._1 + " = " + entry._2)
for(entry <- List(1,2,3) if(entry > 1); if(entry > 2)) println(entry)
for(entry <- Map(1->'a', 2->'b', 3->'c')) yield entry._1 // return list of things from for loop

```
  
*Searchability*
```
Array(1,2,3).filter {_ > 2}.find {_ > 2}
Map(1->'a', 2->'b', 3->'c').filter {_._1 > 2}.find {_._1 > 2}
Map(1->'a', 2->'b', 3->'c').contains(1)
Map(1->'a', 2->'b').max
Map(1->'b', 2->'a').maxBy(_._2)
List(1,1,2,2,3,3).distinct
```
*Modifiability (INSERT, DELETE, UPDATE)*
```
1::List(2,3)
(ListBuffer.empty[Int]) += 1
(ListBuffer.empty[Int]) -= 1
List(1) ++ List(2)
Map(1->'a') ++ Map(1->'b')
Map.empty ++ List((1,'a'), (2,'b'))
Set(1,2,3) -- Set(1)
ListBuffer(1,2,3,4).remove(0)
ListBuffer(1,2,3,4).remove(0, 3)
(ListBuffer(1))(0) = 8
List(1,2,3).drop(1)
List(1,2,3).dropWhile( _ == 1) //stops at first false
```
*Sortability*
```
List(3,2,1).sorted
List(3,1,2).sortWith(_ > _)
List(2,3,1).sorted(Ordering.Int.reverse)
List("3a", "2b", "1c").sortBy( (x:String)=>(x.charAt(0), x.charAt(1)) )
```

*Mergingability*
```
Map(1->'a', 2->'b', 3->'c').map {_._2}
Map(1->'a', 2->'b').zip( Map(3->'c') )
Map(1->'a', 2->'b', 3->'c').partition(_._1 % 2 == 0)
Map(1->'a', 2->'b', 3->'a').groupBy(_._2)
List(List(1,2), List(3)).flatten
List(1,2,3).flatMap(List(_))
Map(1->'a',2->'b',3->'c').flatMap(entry=>Map(entry._2 -> entry._1, entry._1->entry._2))
(List(1,2,3) grouped 2).foreach(println)
(List(1,2,3) sliding 2).foreach(println)
Map(1->'a', 2->'b', 3->'c') takeRight 2
Map(1->'a', 2->'b', 3->'c') dropRight 2
Map(1->'a',2->'b',3->'c').foldLeft(1)((x,y)=>{ x + y._1})
Map(1->'a', 2->'b', 3->'c').reduce((_._1 -> _._2))
Map(1->'a', 2->'b', 3->'c').collect { case b if (b._1 > 2) => b }
```






