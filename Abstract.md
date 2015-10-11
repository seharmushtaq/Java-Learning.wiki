What is Abstract?

A class that is declared with the keyword abstract is known as abstract class in java. It can have abstract and non-abstract methods. Abstraction is a process of hiding the implementation details and showing only functionality to the users.Another way it shows only important things to the users and hide internal details. Forexample sending sms you just type the text and send the message.You don't know the internal processing about the message delivery.

Ways to achieve Abstraction?

There are 2 ways to achieve abstraction in java.

Abstraction class

Interface

Abstract Class in java?

A class that is declared as abstract is known ac abstract class.It needs to be extend and its methods implementation It can not be instantiated.

Example Abstract class:

abstract class A{}

Abstract method:

a method that is declared as abstract and does not have implementation is known as abstract method.

Example:

abstract void printStatus();

Example of abstract class that has abstract method:

abstract class bike{

abstract void run();

}

class Hondaextend Bike{

void run(){system.out.println("running safely");}

public static void main(string args[]{

Bike obj=newHonda();

obj.run();

}

}

What is Interface?

An interface is a blueprint of class.It has static constant and abstract method only. The interface in java is a mechanism to achieve fully abstraction and multiple inheritance in java. There can be only abstract methods in the java interface not method body.

### Example:

interface printable{

void print();

}

class A6 implement printable{

public void print(){System.out.println("Hello");}

public static void main(string args[]){

A6 obj=new A6();

obj.print();

}

}