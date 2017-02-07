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


