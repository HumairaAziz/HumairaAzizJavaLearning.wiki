### ****Class :
           A Class is a Keyword. A class can be  define as a template that describe the behaviours and attributes.
           You need to have a class before you can create an object.
  

public class Ali{
String breed;
String colour;
void sleeping(){
}
void eating(){
}
void walking(){
}

Local variables: 
                      Variables defined inside methods, constructors or blocks are called local
variables. The variable will be declared and initialized within the method and the variable will
be destroyed when the method has completed.


Instance variables:
 
                  Instance variables are variables within a class but outside any method.
These variables are initialized when the class is instantiated. Instance variables can be
accessed from inside any method, constructor or blocks of that particular class.
Class variables: Class variables are variables declared with in a class, outside any method,
with the static keyword.
A class can have any number of methods to access the value of various kinds of methods. In the
above example barking(),hungry() and sleeping  are Methods.

Constructors:

              Every class has a constructor. If we do not explicitly write a constructor
 for a class the Java compiler builds a default constructor for that class.
Each time a new object is created, at least one constructor will be invoked. The main rule of
constructors is that they should have the same name as the class. A class can have more than one
constructors.

public class why Java{
public Java(){
}
public why Java(String name){
  } 
}

Modifiers:

          Modifiers are keywords. There are following:
1:Java Access Modifiers
2:Non Access Modifiers

Access Control Modifiers:

Visible to the package, the default. No modifiers are needed.
Visible to the class only (private).
Visible to the world (public).
Visible to the package and all subclasses (protected).
Non Access Modifiers:
                   Java provides a number of non-access modifiers
 to achieve many other functionality.
The static modifier for creating class methods and variables
The final modifier for finalizing the implementations of classes, methods, and variables.
****The abstract modifier for creating abstract classes and methods.
The synchronized and volatile modifiers, which are used for threads.

Private Access Modifier:

Methods, Variables and Constructors that are declared private can only be accessed within the declared class itself.
Private access modifier is the most restrictive access level. Class and interfaces cannot be private.
Variables that are declared private can be accessed outside the class if public getter methods are present in the
class.
Example:
       Public why Java{
        private string;
        private char;
}
       
Public Access Modifier:

A class, method, constructor, interface etc declared public can be accessed from any other class. Therefore fields,
methods, blocks declared inside a public class can be accessed from any class belonging to the Java Universe.
However if the public class we are trying to access is in a different package, then the public class still need to be
imported.
Example:
        public static void main(String[] arguments){
}

