## Singleton Pattern:
    -> The singleton pattern is a design pattern that restricts the instantiation of a class to one object.This is useful 
       when exactly one object is needed to coordinate actions across the system, such as in logging, configuration settings,
       or database connections.
     ->There are several ways to implement the Singleton pattern in Java:
       1.Eager Initialization
       2.Lazy Initialization
       3.Thread-safe Singleton 
       4.Bill Pugh Singleton Design
       5.Enum Singleton
      ````````` import java.io.Serializable;`````````

 `````````public class SingletonPattern implements Cloneable,Serializable {`````````

 `````````private static SingletonPattern objSingletonPattern = null;`````````

 `````````private SingletonPattern(){`````````
	`````````if(objSingletonPattern != null){`````````
		`````````throw new RuntimeException("Do not try to break the Singleton class");`````````
	`````````}`````````
 `````````}`````````

 `````````public static SingletonPattern getInstance(){`````````
	
    `````````if (null == objSingletonPattern) {`````````
        `````````// block so other threads cannot come into while initialize`````````
        `````````synchronized (SingletonPattern.class) {`````````
            `````````// recheck again. maybe another thread has initialized before`````````
            `````````if (null == objSingletonPattern) {`````````
            	`````````objSingletonPattern = new SingletonPattern();`````````
            `````````}`````````
        `````````}`````````
    `````````}`````````
	`````````return objSingletonPattern;`````````

 `````````}`````````

 `````````//This method is called immediately after an object of this class is deserialized.`````````
 `````````protected Object readResolve() {`````````
 `````````// Instead of the object we�re on, return the class variable singleton`````````
 `````````return objSingletonPattern;`````````
 `````````}`````````

 `````````public Object clone() throws CloneNotSupportedException {`````````
	   `````````throw new CloneNotSupportedException();`````````
	`````````}`````````

 `````````public static void main(String[] args)`````````
 `````````{`````````
    `````````SingletonPattern.getInstance();	`````````
 `````````}`````````

 `````````}`````````

 `````````}`````````