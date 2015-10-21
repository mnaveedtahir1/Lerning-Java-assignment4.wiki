Abstract Classes:

           Abstract classes to get common charistes of the subclasses. It can be only used as a supper class by its sub classes.Abstract class are used to create template for it sub classes down the hierarchy.
The general method to create abstract class as under

Public class abstract  student{

Create method//
}
Interface Class  :

     An interface is a collection of abstact methods. A class implements an interface , therebly inheriting the abstract method of the interface .So it is kind of  singing a contract  you agree  if u implement this interface then you have to use it. It is just pattern it can’t do anything itself.
The syntax of interface as under:
Pbulic class dear Int implement animal{

Pbulic void eat(){

System.out.println(Dear eat);

}

Pbulic void travel(){

System.out.println(Dear travel);

}

Pbulic void legs(){

Return 0;

}
Pbulic ststic void main(string{},args)

{
DearInt i   = new DearInt();

i.eat();

i.travel(); 
   
         }

}

Difference between Abstract and Interface:
  	   
Abstract classes  can extend  only one
Class or one class at time.	1.  Interface can extent any numbr of interfaces at time	   
Abstract classes can extend from a class         Or from an abstract class	2.   Interface can extend only from an interface                        	   
Abstract classes can have both abstract and concrete methods.	3.Interface can only abstract method.	   
A class can extend only one abstract class.	4.A class can implement any number of interfaces.	   
An abstract class keyword’Abstract’ is mandatory to declare a method as an abstract.	5.In an interface keyword’Abstract’ is optional to declare a method as an abstract.	 
