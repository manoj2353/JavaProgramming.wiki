Welcome to the JavaProgramming wiki!

# OOP's Concepts:

## 1. Inheritance :  
## 2. Abstract Class: 
        A Java abstract class is a class that can't be instantiated.That means you cannot 
       create new instances of an abstract class. It works as a base for subclasses.                                 
       abstract class Book{
         String title;
        abstract void setTitle(String s);
        String getTitle(){
          return title;
       } 
        }
      ->  If you try to create an instance of this class like the following line you will get an error:
        Book new_novel=new Book(); 
## 3. Method Overriding: 
    Note:When overriding a method, you should precede it with the @Override annotation. 
    The parameter(s) and return type of an overridden method must be exactly the same as those of the 
    method inherited from the supertype.
    -> When a method in a subclass overrides a method in superclass, it is still possible to call the 
       overridden method using super keyword. If you write super.func() to call the function func(), it will
       call the method that was defined in the superclass.