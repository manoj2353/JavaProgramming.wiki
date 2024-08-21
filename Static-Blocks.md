# Static Blocks:
  A static block in Java, also known as a static initialization block, is a block of code inside a class that is executed
  when the class is first loaded into the Java Virtual Machine (JVM). Static blocks are used to initialize static variables
   and execute any setup code that needs to run before the class can be used.


****NOTES **** :Static is aligned with class and we can call static blocks and static methods with the help of class name. Static methods are used when there is utility of particular operation again and again we can define static methods and use them where ever we require those. Static methods cannot be override even though we can create the static method  in the child class but it is aligned with the sub class only.

## Syntax of Static Block
  A static block is defined using the static keyword followed by a block of code enclosed in curly braces {}. Multiple static
  blocks are allowed, and they are executed in the order they appear in the class.
         public class MyClass {
         static {
          // Code to be executed when the class is loaded
           }
          }


## Key Points
### 1.Execution Timing:
Static blocks are executed when the class is first loaded by the JVM. This happens before any static methods or variables are accessed. 
### 2.Multiple Static Blocks:
If a class has multiple static blocks, they are executed in the order they appear in the class.
### 3.Initialization of Static Variables: 
Static blocks are commonly used for complex initialization of static variables that cannot be done in a single line of code. 
### 4.Exception Handling:
Static blocks can contain exception handling code. If an exception is thrown in a static block, it can prevent the class from being loaded.