Welcome to the JavaProgramming wiki!

# OOP's Concepts:

## 1. Inheritance :  
## 2. Abstract Class: 
        A Java abstract class is a class that can't be instantiated. That means you cannot create new instances of an abstract class. It works 
   as a base for subclasses.                                 
   abstract class Book{
     String title;
     abstract void setTitle(String s);
     String getTitle(){
        return title;
      } 
    }
  -> If you try to create an instance of this class like the following line you will get an error:
        Book new_novel=new Book(); 