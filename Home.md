Welcome to the DesignPatterns wiki!

Structural Patterns	Decorator Pattern	The Decorator Pattern attaches additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality.
		
		
Behavioral	Strategy Pattern	Take the parts that vary and encapsulate them, so that later you can alter or extend the parts that vary without affecting those that don’t.
	Observer Pattern	The Observer Pattern defines a one-to-many relationship between a set of objects.When the state of one object changes, all of its dependents are notified.
		
		
Creational 	Builder Pattern	Builder pattern was introduced to solve some of the problems with Factory and Abstract Factory designpatterns when the Object contains a lot of attributes.
	Singleton	Lazy initialization which mean only if a object is required it will be created ,which mean new operator insite the getinstance method ,eager initialization which mean new operator at declaration level and getinstance will simply return ,this object will be created by JVM when the class is loaded. Tis was also meant to be thread safe to add synchronized keyworn on getinstance when new operator is inside it
	Factory Method	Define an interface for creating an object, but let subclasses decide which class to instantiate. Factory Method lets a class defer instantiation to subclasses. With the Factory pattern, you produce implementations (Apple, Banana, Cherry, etc.) of a particular interface -- say, IFruit.
	Abstract factory	With the Abstract Factory pattern, you produce implementations of a particular Factory interface -- e.g., IFruitFactory. Each of those knows how to create different kinds of fruit.
