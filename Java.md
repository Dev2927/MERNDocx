*Q1. JDK, JRE and JVM?*

JDK, JRE, and JVM are components of the Java platform used for developing and running Java applications. The JDK provides development tools, the JRE represents the runtime environment, and the JVM executes Java bytecode.

- JDK provides tools to compile, debug, and run Java applications.
- JRE provides the libraries and runtime components needed to execute Java programs.
- JVM executes Java bytecode and manages memory and other runtime operations.

# JDK (Java Development Kit)

The Java Development Kit (JDK) is a software development kit containing tools required to develop, compile, test, and debug Java applications.Key Components of JDK:

- javac compiles Java source files (.java) into bytecode (.class).
- java launches Java applications.
- jdb provides debugging capabilities.
- jar packages Java classes and resources into JAR files.
- javadoc generates documentation from Java source code.

# JRE (Java Runtime Environment)

The Java Runtime Environment (JRE) traditionally refers to the components required to run Java applications. It primarily consists of the JVM and supporting runtime libraries.

- JVM executes compiled Java bytecode.
- Core libraries provide built-in functionality for strings, collections, and input/output.
- Supporting runtime components provide resources required during execution.

Note: Since Java 11, Oracle has not provided a separate JRE, but applications can use the full JDK or custom runtime images created using jlink.

# JVM (Java Virtual Machine)

The Java Virtual Machine (JVM) is the runtime engine responsible for executing Java bytecode. It loads compiled .class files and executes them on the underlying operating system and hardware.

- Class loading loads required Java classes into memory.
- Bytecode verification checks bytecode for validity and type safety.
- Execution uses interpretation and Just-In-Time (JIT) compilation to run bytecode.
- Memory management allocates and manages runtime memory.
- Garbage collection reclaims memory occupied by unreachable objects.

*Q2. The four OOP pillars?*

Object-Oriented Programming (OOP) is a programming paradigm based on the concept of objects that contain data (fields) and behavior (methods). It focuses on designing software that closely represents real-world entities. It is used to:

- Improves code reusability
- Enhances maintainability and scalability
- Makes programs easier to understand and manage

# Characteristics of OOP

* Class

A Class in Java is a blueprint or template used to create objects. It defines the properties (data) and behaviors (methods) that objects of that class will have.

- A class is a user-defined data type.
- It contains variables (fields) and methods.
- Multiple objects can be created from a single class.

Example: A Car represents a class (blueprint), while BMW, Mercedes, and Audi represent objects (instances) created from that class.

![alt text](image-22.png)

* Object

An Object in Java is an instance of a class that represents a real-world entity. It is used to access the variables and methods defined inside a class.

- State: Represents the current data or attributes of an object.
- Behavior: Represents the actions that an object can perform.
- Identity: Every object has a unique identity in memory that distinguishes it from other objects, even if they contain the same data.

Example: Dog is a class, Tommy is an object of that class.

![alt text](image-23.png)

* Constructor

A Constructor is a special member of a class that is automatically invoked when an object is created. It is primarily used to initialize the object's data members and set up the initial state of an object.

- Constructor name must be the same as the class name.
- It does not have any return type, not even void.
- It is automatically called when an object is created using the new keyword.
- Constructors help initialize object properties during object creation.

Example: When creating a Car object, a constructor can automatically assign values such as brand, model, and color.

Types of Constructor

![alt text](image-24.png)

- Default Constructor: A constructor that does not accept any parameters and initializes an object with default values.

- Parameterized Constructor: A constructor that accepts parameters to initialize an object with specific values.

- Copy Constructor: A user-defined constructor that creates a new object by copying the data of another object of the same class.

- Private Constructor: A constructor declared with the private access modifier that prevents object creation from outside the class.

* Abstraction

Abstraction in Java is the process of hiding implementation details and showing only the essential features of an object. It helps users focus on what an object does rather than how it does it.

- Hides complexity: Internal implementation details are hidden from the user.
- Improves maintainability: Changes in implementation do not affect the user code.
- Enhances flexibility: Supports loose coupling through abstract classes and interfaces.

Example: An ATM or a coffee machine represents abstraction, where the user interacts with simple operations while the internal working and implementation details remain hidden.

How to Achieve Abstraction

- It is achieved in Java using abstract classes and interfaces.
- Interfaces can provide 100% abstraction, while abstract classes provide partial abstraction.

![alt text](image-25.png)

Example: Abstract class defines a common base (Shape) using inheritance, while an interface (Drawable) defines behavior implemented by multiple classes.

![alt text](image-26.png)

* Encapsulation

Encapsulation is the process of wrapping data and methods into a single unit, usually a class, and restricting direct access to the data. It acts as a protective shield that prevents data from being accessed directly from outside the class.

- Data members are hidden using the private access modifier.
- Access to data is provided through public getter and setter methods.
- It improves data security, maintainability, and controlled access.

![alt text](image-27.png)

* Inheritance

Inheritance is a core OOP concept in Java that allows one class to acquire the fields and methods of another class using the extends keyword. It represents an “is-a” relationship between classes.

- The class being inherited is called the superclass, and the inheriting class is the subclass.
- A subclass can use existing features of the superclass and also add its own.
- Inheritance promotes code reusability and reduces redundancy.

Example: Dog, Cat, Cow can be Derived Class of Animal Base Class. 

![alt text](image-28.png)

Types of Inheritance

- Single Inheritance: One subclass inherits from one superclass.

- Multilevel Inheritance: A class is derived from another derived class, forming a chain.

- Hierarchical Inheritance: Multiple subclasses inherit from a single superclass.

- Multiple Inheritance (through Interface): A class inherits from multiple interfaces since Java does not support multiple inheritance using classes.

- Hybrid Inheritance (through Interface): A combination of two or more types of inheritance, achievable using interfaces.

* Polymorphism

Polymorphism means “many forms”, where a single entity can behave differently in different situations. In Java, it allows the same method or object to show different behavior based on context.

- Same method, different behavior depending on the object
- Achieved through method overloading and method overriding

Example: Different animals represent polymorphism, where the same method speak() produces different outputs like Bark, Meow, and Moo depending on the object.

![alt text](image-29.png)

# Types of Polymorphism

Polymorphism in Java is mainly of 2 types as mentioned below:

- Compile-time Polymorphism(Method Overloading) :Achieved when multiple methods have the same name but different parameters. The method call is resolved at compile time.

- Runtime Polymorphism (Method Overriding ): Achieved when a subclass provides a specific implementation of a method already defined in its superclass. The method call is resolved at runtime based on the object

# Advantage of OOP over Procedure-Oriented Programming Language

Object-oriented programming (OOP) offers several key advantages over procedural programming:

- Code can be reused through classes, objects, inheritance, and methods.
- Programs are easier to organize and maintain.
- Large programs can be divided into smaller and manageable parts.
- Data can be protected using encapsulation.
- Changes in one part of the program have less impact on other parts.
- Makes it easier to develop and maintain large applications.
- Supports concepts like inheritance, polymorphism, and abstraction.

# Limitations of OOP

While OOP provides many benefits, it also has some limitations:

- Steeper Learning Curve: Concepts such as classes, objects, inheritance, polymorphism, abstraction, and encapsulation can be challenging for beginners.

- Additional Overhead for Small Programs: OOP may introduce extra classes and structure that are unnecessary for simple applications.

- Increased Design Complexity: Designing a proper class hierarchy and object relationships requires careful planning.

- Higher Memory Consumption: Creating and managing a large number of objects can require more memory compared to procedural approaches.

*Q3. Interface vs abstract class?*

Abstract classes and interfaces are used in Java to achieve abstraction and design flexible applications. They define a structure that other classes must follow, helping in code reusability and maintainability. While both serve similar purposes, they differ in implementation and usage.

- Abstract class can have both abstract and normal methods, while interface mainly contains abstract methods.
- A class can extend only one abstract class, but can implement multiple interfaces.
- Abstract class can have constructors and variables, whereas interface contains only constants and no constructors.

![alt text](image-30.png)

# Abstract Class

An abstract class is a class that cannot be instantiated and is used as a base for other classes. It can contain both abstract (unimplemented) and concrete (implemented) methods.

- Supports both abstract and non-abstract methods.
- Allows constructors and instance variables.

abstract class Shape {

    // Abstract method
    abstract double area();

    // Concrete method
    void display() {
        System.out.println("This is a shape");
    }
}

class Circle extends Shape {

    int radius = 5;

    // Implementing abstract method
    @Override
    double area() {
        return 3.14 * radius * radius;
    }
}

public class Main {
    public static void main(String[] args) {

        Shape shape = new Circle();  // Upcasting
        shape.display();
        System.out.println("Area of Circle: " + shape.area());
    }
}

Output - This is a shape -> Area of Circle: 78.5

Explanation: Shape is an abstract class with an abstract method area() and a concrete method display(). Circle extends it and implements area(). Using Shape shape = new Circle(); shows upcasting, and calling shape.area() demonstrates runtime polymorphism.

# Interface

An interface is a blueprint that defines a set of methods a class must implement. It focuses on behavior rather than implementation.

- All methods are abstract by default (except default/static methods in Java 8+).
- Supports multiple inheritance.

// Interface
interface Drawable {
    void draw();
}

// Implementation class
class Rectangle implements Drawable {
    @Override
    public void draw() {
        System.out.println("Drawing Rectangle");
    }
}

// Main class
public class Main {
    public static void main(String[] args) {
        // Interface reference pointing to implementation object
        Drawable d = new Rectangle();
        d.draw();
    }
}

Output - Drawing Rectangle

Explanation: Drawable is an interface with method draw(). Rectangle implements it and defines the method. Drawable d = new Rectangle(); shows polymorphism, and d.draw() executes the Rectangle method at runtime.

*Q4. Why is String immutable?*

Strings are one of the most commonly used objects in Java. A String is immutable, which means that once a String object is created, its value cannot be changed.

- Strings are stored in a String Pool, allowing reuse of objects and reducing memory overhead.
- Multiple threads can safely share the same string object without synchronization.

public class Main{
    
    public static void main(String[] args) {

        String str = "Hello";

        str.concat(" World");

        System.out.println(str);
    }
}

Output -> Hello

Explanation: In the above example, the concat() method does not modify the original String object. When str.concat(" World") is executed:

- A new String object "Hello World" is created.
- The original String "Hello" remains unchanged.
- Since the new object is not assigned to any variable, it is discarded.

![alt text](image-31.png)

The original String "Hello" remains unchanged because Strings are immutable in Java. The concat() method creates a new String object "Hello World", but since it is not assigned to any variable, the output remains "Hello".

# How to Modify a String?

Since Strings cannot be modified directly, you must store the result in a new reference.

public class Main{
    
    public static void main(String[] args) {

        String str = "Hello";

        str = str.concat(" World");

        System.out.println(str);
    }
}

Output -> Hello World

Explanation: Here, the newly created String object is assigned back to str, so the reference now points to the updated String.

# Why Are Strings Immutable

- Security: Prevents sensitive data such as passwords, file paths, and URLs from being modified after creation.
- String Pool Optimization: Allows multiple references to safely share the same string object, saving memory.
- Thread Safety: Multiple threads can access the same string object without synchronization issues.
- HashCode Caching: The hashcode remains constant, improving the performance of collections like HashMap.
- Better Memory Management: Immutable strings can be reused, reducing unnecessary object creation.

*Q5. == vs equals(), and the hashCode contract?*

Java.lang.object has two very important methods defined: public boolean equals(Object obj) and public int hashCode().

# equals() method

In java equals() method is used to compare equality of two Objects. The equality can be compared in two ways:

- Shallow comparison: The default implementation of equals method is defined in Java.lang.Object class which simply checks if two Object references (say x and y) refer to the same Object. i.e. It checks if x == y. Since Object class has no data members that define its state, it is also known as shallow comparison.

- Deep Comparison: Suppose a class provides its own implementation of equals() method in order to compare the Objects of that class w.r.t state of the Objects. That means data members (i.e. fields) of Objects are to be compared with one another. Such Comparison based on data members is known as deep comparison.

Syntax: public boolean equals  (Object obj)

// This method checks if some other Object
// passed to it as an argument is equal to 
// the Object on which it is invoked.

# hashCode() method

It returns the hashcode value as an Integer. Hashcode value is mostly used in hashing based collections like HashMap, HashSet, HashTable....etc. This method must be overridden in every class which overrides equals() method.

Syntax: public int hashCode()

// This method returns the hash code value 
// for the object on which this method is invoked.

The general contract of hashCode is:

- During the execution of the application, if hashCode() is invoked more than once on the same Object then it must consistently return the same Integer value, provided no information used in equals(Object) comparison on the Object is modified. It is not necessary that this Integer value to be remained same from one execution of the application to another execution of the same application.

- If two Objects are equal, according to the equals(Object) method, then hashCode() method must produce the same Integer on each of the two Objects.

- If two Objects are unequal, according to the equals(Object) method, It is not necessary the Integer value produced by hashCode() method on each of the two Objects will be distinct. It can be same but producing the distinct Integer on each of the two Objects is better for improving the performance of hashing based Collections like HashMap, HashTable...etc.

Note: Equal objects must produce the same hash code as long as they are equal, however unequal objects need not produce distinct hash codes

*Q6. String vs StringBuilder vs StringBuffer?*

Java provides String, StringBuilder, and StringBuffer classes to represent and manipulate sequences of characters. They differ primarily in mutability, thread safety, and performance.

- String objects are immutable, whereas StringBuilder and StringBuffer objects are mutable.
- StringBuffer provides synchronized operations, while StringBuilder does not.

# String

String represents an immutable sequence of characters. Once a String object is created, its contents cannot be modified. Operations such as concat(), replace(), and substring() return a string result without modifying the original object.

public class Geeks {
    public static void main(String[] args){

        String str = "Hello";

        // Concatenation does not modify the original string
        str.concat(" World");

        System.out.println(str);
    }
}

Output -> Hello

Explanation: The concat() method returns a new string containing "Hello World". Since the returned value is not assigned to str, the original string remains unchanged.

# StringBuilder

StringBuilder represents a mutable sequence of characters introduced in Java 5. It supports modifications using methods such as append(), insert(), delete(), and reverse() without replacing the existing StringBuilder object.

public class Geeks{
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder("Hello");

        // Modify the existing object
        sb.append(" World");

        System.out.println(sb);
    }
}

Output -> Hello World

Explanation: The append() method modifies the contents of the existing StringBuilder object. Since its methods are not synchronized, it is generally efficient for repeated string modifications within a single thread.

# StringBuffer

StringBuffer represents a mutable sequence of characters with synchronized operations. It is suitable when multiple threads need to modify the same character sequence safely.

public class Geeks{
    public static void main(String[] args) {

        StringBuffer sb = new StringBuffer("Hello");

        // Modify the existing object
        sb.append(" World");

        System.out.println(sb);
    }
}

Output -> Hello World

Explanation: The append() method modifies the existing StringBuffer object. Its synchronization protects individual operations when multiple threads access the same object.

*Q7. Overloading vs overriding?*

Method Overloading and Method Overriding are two important concepts in Java that enable polymorphism. Overloading allows multiple methods with the same name but different parameters within the same class, while overriding allows a subclass to provide a specific implementation of a method already defined in its parent class.

- Both concepts improve code reusability and readability.
- Overloading achieves compile-time polymorphism, whereas overriding achieves runtime polymorphism.
- They help create flexible and maintainable object-oriented applications.

![alt text](image-32.png)

# Method Overloading (Compile-Time Polymorphism)

Method Overloading occurs when multiple methods in the same class have the same name but different parameter lists. It allows a method to perform similar operations with different types or numbers of inputs.

- Methods must differ in the number, type, or order of parameters.
- The method to execute is determined by the compiler at compile time.

public class OverloadDemo {

    static int my_Sum(int a, int b) {
        return a + b;
    }

    static int my_Sum(int a, int b, int c) {
        return a + b + c;
    }

    public static void main(String[] args) {

        System.out.println(
            "my_Sum with 2 int parameters: "
            + my_Sum(4, 6));

        System.out.println(
            "my_Sum with 3 int parameters: "
            + my_Sum(4, 6, 7));
    }
}

Output - my_Sum with 2 int parameters: 10, my_Sum with 3 int parameters: 17

Explanation: The my_Sum() method is overloaded by defining multiple methods with the same name but different parameter lists. The compiler chooses the appropriate method based on the number of arguments passed. This demonstrates compile-time polymorphism.

# Method Overriding (Runtime Polymorphism)

Method Overriding occurs when a subclass provides its own implementation of a method already defined in the parent class. It allows the same method to behave differently based on the object's actual type.

- The method in the child class must have the same signature as the parent class method.
- The method to execute is determined by the JVM at runtime.

// Parent class
class Calculator {

    public int my_Sum(int a, int b) {

        System.out.println("Parent class sum method:");
        return a + b;
    }
}

// Child class
class AdvancedCalculator extends Calculator {

    @Override
    public int my_Sum(int a, int b) {

        System.out.println(
            "Child class overridden sum method:");

        return a + b + 10;
    }
}

// Main class
public class OverrideDemo {

    public static void main(String[] args) {

        Calculator calc1 = new Calculator();
        System.out.println(
            "Result: " + calc1.my_Sum(5, 10));

        AdvancedCalculator calc2 =
            new AdvancedCalculator();
        System.out.println(
            "Result: " + calc2.my_Sum(5, 10));

        // Runtime Polymorphism
        Calculator calc3 =
            new AdvancedCalculator();

        System.out.println(
            "Result: " + calc3.my_Sum(5, 10));
    }
}

Output: Parent class sum method:
Result: 15
Child class overridden sum method:
Result: 25
Child class overridden sum method:
Result: 25

Explanation: The child class overrides the my_Sum() method of the parent class. When a Calculator reference points to an AdvancedCalculator object, Java calls the overridden method at runtime. This demonstrates runtime polymorphism (dynamic method dispatch).

# @Override Annotation

The @Override annotation tells the compiler that a method is intended to override a method from a superclass or implement a method from a superinterface.

class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {

    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}

# Why use @Override?

- Makes the programmer's intention clear.
- Helps the compiler detect mistakes.
- Prevents accidental method overloading when overriding was intended.
- Improves code readability and maintainability.

*Q8. final, finally, finalize?*

In Java, final, finally, and finalize() are three distinct concepts used for different purposes. Although their names are similar, they differ in syntax, behavior, and usage.

- final prevents variable reassignment, method overriding, and class inheritance.
- finally executes code when control leaves a try statement under normal execution conditions.
- finalize() is a legacy cleanup method that is deprecated for removal and should not be used in modern Java applications.

# final Keyword

The final keyword is used with variables, methods, and classes to apply restrictions.

- A final variable cannot be reassigned after initialization.
- A final method cannot be overridden by a subclass.
- A final class cannot be extended

Syntax: final dataType variableName = value;

Example: Program to demonstrates the value of the variable cannot be changed once initialized.

class Geeks{
    public static void main(String[] args){
        final int value = 100;
        System.out.println("Value: " + value);

        // value = 200; // Compile-time error
    }
}

Output -> Value: 100

Explanation: The variable value is declared final, so it cannot be reassigned after initialization. Uncommenting value = 200; produces a compilation error such as: Note: cannot assign a value to final variable value

# finally Block

The finally block is used in exception handling. It normally executes when control leaves the associated try or catch block, whether an exception occurs or not.

- Commonly used for cleanup operations.
- May not execute if the JVM terminates or execution never reaches the block.

Syntax:

try{
    // Code that may throw an exception
} catch (ExceptionType e){
    // Handle the exception
} finally{
    // Cleanup code
}

class Geeks{
    public static void main(String[] args){
        try{
            int result = 10 / 0;
            System.out.println(result);
        } catch (ArithmeticException e){
            System.out.println("Exception caught");
        } finally {
            System.out.println("Finally block executed");
        }
    }
}

Explanation: Dividing an integer by zero throws an ArithmeticException. The catch block handles the exception, and the finally block executes afterward.

Note: A finally block is not guaranteed to execute if the JVM terminates unexpectedly or System.exit() terminates the JVM before the block runs. For closing resources, try-with-resources is generally preferred.

# finalize() Method

The finalize() method is a legacy method defined in the Object class. It was historically used to perform cleanup before garbage collection, but its execution is not guaranteed.

- It was deprecated in Java 9 and deprecated for removal in Java 18.
- It may execute late or never execute, depending on the JVM and runtime configuration.
- Modern Java programs should use try-with-resources and AutoCloseable for resource cleanup instead.

Syntax:

@Override
protected void finalize() throws Throwable{
    // Legacy cleanup logic
}

The syntax is shown only for understanding older Java code. New applications should not implement finalize().

*Q9. What does static mean?*

The static keyword is used to declare class-level variables, methods, initialization blocks, and nested classes. Static members belong to the class rather than individual objects.

- Static variables share a single value across all instances of a class.
- Static methods can be called using the class name without creating an object.
- Static blocks initialize class-level data when the class is initialized.

# Types of Static Members

The static keyword can be used with four main components.

1. Static Variables

A static variable belongs to the class and has one shared value across its instances.

class Student{
    int rollNo;
    String name;

    // Shared static variable
    static String trainingCenter = "GFG";
    Student(int rollNo, String name){
        this.rollNo = rollNo;
        this.name = name;
    }
    void display(){
        System.out.println(rollNo + " " + name + " " + trainingCenter);
    }
}
public class Geeks{
    public static void main(String[] args){
        Student s1 = new Student(101, "Ravi");
        Student s2 = new Student(102, "Amit");
        s1.display();
        s2.display();
    }
}

Output - 101 Ravi GFG, 102 Amit GFG

Explanation: Both Student objects access the same static variable trainingCenter, while their instance variables store different values.

2. Static Blocks

A static block executes when the class is initialized. It is commonly used to initialize static variables that require additional logic.

class Geeks{
    static int a = 10;
    static int b;

    // Static initialization block
    static{
        b = a * 4;
        System.out.println("Static block executed");
    }
    public static void main(String[] args){
        System.out.println("Value of b: " + b);
    }
}

Output - Static block executed, Value of b: 40

Explanation: The static block executes during class initialization and assigns the value 40 to b before the main() method runs.

3. Static Methods

A static method belongs to the class and can be invoked without creating an object. It cannot directly access instance variables or methods without an object reference.

class Geeks{

    // Static method
    static void display(){
        System.out.println("Hello, Geeks!");
    }
    public static void main(String[] args){

        // Call using class name
        Geeks.display();
    }
}

Output - Hello, Geeks!

Explanation: The display() method is invoked directly using the class name because it is declared static.

4. Static Nested Classes

A static nested class is declared inside another class using the static keyword. Unlike a non-static inner class, it does not require an instance of the enclosing class.

class Outer{
    static class Inner{
        void show(){
            System.out.println("Static Nested Class");
        }
    }
    public static void main(String[] args){

        // Create nested class object
        Outer.Inner obj = new Outer.Inner();
        obj.show();
    }
}

Output - Static Nested Class

Explanation: The Inner class can be instantiated without creating an object of Outer.

*Q10. Is Java pass by value or by reference?*

In order to understand more of how the java is processing the parameter in methods and functions, lets compare the java program with a C++ code which would make it more clear and helps you get the major difference between how the parameters are being passed to any methods or functions wrt passing parameters by value and with reference and it is the reason why Java is Strictly Pass by Value!.

import java.io.*;

class GFG {
    // The parameters x and y in add method takes a and b.
    static int add(int x, int y)
    {
        {
            x += y;
            return x;
        }
    }
    public static void main(String[] args)
    {
        int a = 1, b = 2;
        add(a, b);
        // The addition of two values is done using the sum
        // function and the values of a does not change.
        System.out.println("After the add function a = "
                           + a);
        System.out.println("After the add function b = "
                           + b);
    }
}

Output:

After the add function a = 1
After the add function b = 2

*Q11. How do you make a class immutable?*

In Java, immutability means that once an object is created, its internal state cannot be changed. Immutable classes in Java provide many advantages like thread safety, easy debugging and all. In Java, all the wrapper classes (like Integer, Boolean, Byte, Short) and the String class is immutable. We can create our own immutable class as well.

# Immutable Class

An immutable class is a class whose objects cannot be changed once created. If we do any modification, it results in a new object. This method is used in concurrent applications.

# Rules for Creating an Immutable Class

- The class must be declared as final so that child classes cannot be created.

- Data members in the class must be declared private so that direct access is not allowed.

- Data members in the class must be declared as final so that we can’t change their value after object creation.

- A parameterized constructor should initialize all the fields, performing a deep copy so that data members can't be modified with an object reference.

- Deep Copy of objects should be performed in the getter methods to return a copy rather than returning the actual object reference.

Note: There should be no setters or in simpler terms, there should be no option to change the value of the instance variable.

// Java Program to Create An Immutable Class
import java.util.HashMap;
import java.util.Map;

// declare the class as final
final class Student {

    // make fields private and final
    private final String name;
    private final int regNo;
    private final Map<String, String> metadata;

    // initialize all fields via constructor
    public Student(String name, int regNo, Map<String, String> metadata) {
        this.name = name;
        this.regNo = regNo;

        // deep copy of mutable object (Map)
        Map<String, String> tempMap = new HashMap<>();
        for (Map.Entry<String, String> entry : metadata.entrySet()) {
            tempMap.put(entry.getKey(), entry.getValue());
        }
        this.metadata = tempMap;
    }

    // only provide getters (no setters)
    public String getName() {
        return name;
    }

    public int getRegNo() {
        return regNo;
    }

    // return deep copy to avoid exposing internal state
    public Map<String, String> getMetadata() {
        Map<String, String> tempMap = new HashMap<>();
        for (Map.Entry<String, String> entry : this.metadata.entrySet()) {
            tempMap.put(entry.getKey(), entry.getValue());
        }
        return tempMap;
    }
}

*Q12. Autoboxing pitfalls?*

Autoboxing is a feature of the Java language introduced in Java 1.5. When a Java compiler makes an automatic conversion between the primitive types and their corresponding object wrapper class, it is called autoboxing. The process of creating a Wrapper class like Float from a primitive type like float is called boxing. And the process of creating a primitive type like int from Wrapper class like Integer is called unboxing.

# Why Do We Need Autoboxing

A primitive type cannot be put into a collection as collections can only hold object references. So as to put a primitive type to collections a programmer would have to always box a primitive type and put into collections. And then on retrieval of the value, he/she would have to unbox it. This would be a pain and was so until java 1.4. The autoboxing and unboxing automates this and hence makes the code easier to read and less painful for developers to write.

# Pitfalls of Autoboxing

* Performance - Autoboxing does create objects which are not clearly visible in the code. So when autoboxing occurs performance suffers.

*Q13. Composition vs inheritance?*

When we want to create a new class and there is already a class that includes some of the code that we want, we can derive our new class from the existing class. In doing this, we can reuse the fields and methods of the existing class without having to write them ourself.

A subclass inherits all the members (fields, methods, and nested classes) from its superclass. Constructors are not members, so they are not inherited by subclasses, but the constructor of the superclass can be invoked from the subclass.

# Types of Inheritance are: 

Single inheritance
Multi-level inheritance
Multiple inheritances
Hybrid inheritance
Hierarchical inheritance

// Java Program Demonstrating
// Inheritance

class A {
    int a, b;
  
    public void add(int x, int y){
        a = x;
        b = y;
        System.out.println("addition of a + b is:"
            + (a + b));
    }
}

// Class B Inheriting Class A
class B extends A 
{  
    public void sum(int x, int y){
        add(x, y);
    }

    public static void main(String[] args){
        B b1 = new B();
        b1.sum(5, 6);
    }
}

Output - addition of a+b is:11 

# Composition

The Composition also provides code reusability but the difference here is we do not extend the class for this.

Example of Composition: Let us take an example of the Library. 

// Java program to illustrate
// the concept of Composition
import java.util.*;

// class book
class Book {

    public String title;
    public String author;

    Book(String t, String a)
    {
        this.title = t;
        this.author = a;
    }
}

// Library class contains
// list of books.
class Library {

    // reference to refer to the list of books.
    private final List<Book> books;

    Library(){
      	books = new ArrayList<>();
    }
  
  	public void add(Book b){
      	books.add(b);
    }

    public List<Book> getTotalBooksInLibrary(){
        return books;
    }
}

class Main
{
    public static void main(String[] args)
    {

        // Creating the Objects of Book class.
        Book b1 = new Book("EffectiveJ Java","Joshua Bloch");
        Book b2 = new Book("Thinking in Java","Bruce Eckel");
        Book b3 = new Book("Java: The Complete Reference","Herbert Schildt");

        // Creating the list which contains the
        // no. of books.
        Library library = new Library();      
        
      	library.add(b1);
        library.add(b2);
        library.add(b3);

        List<Book> bks = library.getTotalBooksInLibrary();
      
        for (Book bk : bks) {
            System.out.println("Title : " + bk.title + " and "
                               + " Author : " + bk.author);
        }
    }
}

Output:

Title : EffectiveJ Java and  Author : Joshua Bloch
Title : Thinking in Java and  Author : Bruce Eckel
Title : Java: The Complete Reference and  Author : Herbert Schildt

*Q14. Explain SOLID*

SOLID principles are five object-oriented design principles used to create maintainable, flexible, and loosely coupled software. They guide the design of classes, interfaces, and dependencies.

- Reduce dependencies between software components.
- Simplify testing, modification, and feature extension.

1. Single Responsibility Principle (SRP)

The Single Responsibility Principle (SRP) that a class should have only one reason to change.

Real-Life Example – Restaurant: Without SRP, a single RestaurantManager class handles food preparation, payment processing, and customer service. With SRP, these responsibilities are divided into Chef, Cashier, and Waiter classes.

2. Open/Closed Principle (OCP)

The Open/Closed Principle (OCP) states that software components should be open for extension but closed for modification.

Real-Life Example – Payment System: An e-commerce application can introduce new payment methods, such as PayPal or UPI, without modifying its existing payment-processing logic.

3. Liskov Substitution Principle (LSP)

The Liskov Substitution Principle states that objects of a derived class should be replaceable for objects of their base class without breaking the expected behavior of the program.

Real-Life Example – Rectangle and Square: A mutable rectangle allows its width and height to change independently, whereas a square must maintain equal sides. Making a mutable square inherit from such a rectangle can violate its expected behavior.

4. Interface Segregation Principle (ISP)

The Interface Segregation Principle states that clients should not be forced to depend on methods they do not use. Large interfaces should be divided into smaller, focused interfaces.

Real-Life Example – Restaurant Menu: A common menu interface containing getVegItems() and getNonVegItems() would force a vegetarian-only restaurant to implement an unnecessary non-vegetarian method. Separate interfaces eliminate this dependency.

*Q15. List vs Set vs Map?*

In Java Collections Framework, List, Set, and Map are the most commonly used collection types for storing and managing data. Each serves a different purpose based on how elements are stored, accessed, and organized. Understanding their differences helps in selecting the most suitable collection for a particular requirement.

- List stores elements in an ordered sequence and allows duplicate values.
- Set stores only unique elements and does not allow duplicates.
- Map stores data in the form of key-value pairs, where each key must be unique.

# Set Interface

The Set interface is a part of the java.util package and is used to store a collection of unique elements. It does not allow duplicate values and is commonly used when data uniqueness is required.

- Stores only unique elements.
- Duplicate values are automatically ignored.
- Provides faster searching compared to a List in many implementations.
- Common implementations are HashSet, LinkedHashSet, and TreeSet.

import java.util.HashSet;
import java.util.Set;

public class SetExample {
    public static void main(String[] args) {

        // Creating a Set
        Set<String> fruits = new HashSet<>();

        // Adding elements
        fruits.add("Apple");
        fruits.add("Banana");
        fruits.add("Mango");
        fruits.add("Orange");
        fruits.add("Apple");   // Duplicate element

        // Displaying Set elements
        System.out.println("Elements in Set: " + fruits);

        // Checking if an element exists
        System.out.println("Contains Mango? " + fruits.contains("Mango"));

        // Removing an element
        fruits.remove("Orange");

        // Displaying updated Set
        System.out.println("After removing Orange: " + fruits);

        // Size of Set
        System.out.println("Total Elements: " + fruits.size());
    }
}

Output:

Elements in Set: [Apple, Mango, Orange, Banana]
Contains Mango? true
After removing Orange: [Apple, Mango, Banana]
Total Elements: 3

# List Interface

The List interface is a part of the java.util package and is used to store an ordered collection of elements. It allows duplicate values and preserves the insertion order of elements.

- Maintains the insertion order of elements.
- Allows duplicate values.
- Supports index-based access to elements.
- Common implementations are ArrayList, LinkedList, and Vector.

import java.util.*;
public class GFG {

    public static void main(String args[])
    {

        // Creating a List
        List<String> al = new ArrayList<>();

        // Adding elements in the List
        al.add("mango");
        al.add("orange");
        al.add("Grapes");

        // Iterating the List
        // element using for-each loop
        for (String fruit : al)
            System.out.println(fruit);
    }
}

Output :

mango
orange
Grapes

# Map Interface

The Map interface is a part of the java.util package and is used to store data in the form of key-value pairs. Each key must be unique, while values can be duplicated.

- Stores data as key-value pairs.
- Keys must be unique.
- Values can be duplicated.
- Common implementations are HashMap, LinkedHashMap, and TreeMap.

import java.util.*;

class MapExample {

    public static void main(String args[])
    {

        // Creating object for Map.
        Map<Integer, String> map
            = new HashMap<Integer, String>();

        // Adding Elements using Map.
        map.put(100, "Amit");
        map.put(101, "Vijay");
        map.put(102, "Rahul");

        // Elements can traverse in any order
        for (Map.Entry m : map.entrySet()) {
            System.out.println(m.getKey() + " "
                               + m.getValue());
        }
    }
}

Output :

100 Amit
101 Vijay
102 Rahul

*Q16. How does HashMap work internally?*

HashMap is a data structure in Java used to store elements in key-value pairs. It uses hashing to provide fast operations like insertion, deletion, and lookup. HashMap is part of the Java Collection Framework and is widely used for efficient data handling.

- HashMap stores data using key-value pairs where keys are unique.
- It provides average O(1) time complexity for basic operations.
- It is not thread-safe and allows one null key and multiple null values.

# Basic Structure of HashMap

Internally, a HashMap is implemented as an array of nodes, where each node stores a key-value pair.

class Node<K, V> {
      int hash;
     K key;
    V value;
   Node<K, V> next;
}

Each Node contains:

- hash: the hash code of the key
- key: the key object
- value: the associated value
- next: reference to the next node in case of a collision

# Hashing and Index Calculation

When a key-value pair is inserted, the hash code of the key is calculated using the hashCode() method, and then an index is derived to find the bucket (array position).

Formula: index = hashCode(key)  & (n - 1)

Here, n is the number of buckets (initially 16 by default). The bitwise AND operation ensures even distribution of entries across buckets.

import java.util.HashMap;
public class GFG{

    public static void main(String[] args){

        HashMap<String, Integer> map = new HashMap<>();
        map.put("apple", 3);
        map.put("banana", 5);
        map.put("orange", 2);

        System.out.println(map.get("banana")); // prints 5
    }
}

Output: 5

# Internal Working of put() Method in HashMap

1. Inserting First Key-Value Pair

When we insert a key-value pair into a HashMap using the put() method, the following internal steps occur: map.put(new Key("vishal"), 20);

Steps:

1. Calculate the hash code of key "vishal" -> suppose it is 118.
2. Calculate the index using the index method -> it becomes 6.
3. Create a node object:

{
  int hash = 118;
  Key key = {"vishal"};
  Integer value = 20;
  Node next = null;
}

Since bucket 6 is empty, the node is placed at index 6.

2. Inserting Second Key-Value Pair

map.put(new Key("sachin"), 30);

- Calculate the hash code of key "sachin" — suppose it is 115.
- Calculate the index using the index method — it becomes 3.
- Create a node object:

{
    
    int hash = 115;
    Key key = {"sachin"};
    Integer value = 30;
    Node next = null;
}

Since bucket 3 is empty, the node is placed at index 3.

3. Inserting Third Key-Value Pair (Collision Example)

map.put(new Key("vaibhav"), 40);

- Calculate the hash code of key "vaibhav" -> suppose it is 118.
- Calculate the index using the index method -> it becomes 6.
- Create a node object:

{
   int hash = 118;
   Key key = {"vaibhav"};
   Integer value = 40;
   Node next = null;
}

At index 6, another node already exists -> this causes a collision.

HashMap then checks:

- If both keys have the same hashCode() and equals(), replace the existing value.
- Otherwise, link the new node to the existing one via a linked list.

![alt text](image-33.png)

*Q17. What if a key is mutated after insertion?*

Its hash may change, so get() looks in the wrong bucket. Use immutable keys.

*Q18. HashMap vs Hashtable vs ConcurrentHashMap?*

1. Locking Mechanism

Synchronized HashMap and HashTable maintain object level lock. i.e the whole map is locked. Only one thread can enter into the map at any moment of time and others have to wait for the lock.

But in ConcurrentHashMap, the whole map is not locked. The map is divided into number of segments and each segment maintains its own lock. Any thread wants to enter into a segment have to acquire that segment’s lock.

This number of segments is decided by the parameter called Concurrency_Level which is passed while instantiating ConcurrentHashMap. By default, it’s value is 16. That means, the map is divided into 16 segments and 16 threads can enter into the map at at time.

2. Which operations are synchronized?

In synchronized HashMap and HashTable, all operations are synchronized. That means, whatever the operation you want to perform on the map, whether it is read or update, you have to acquire object lock.

But in ConcurrentHashMap, only update operations are synchronized. Read operations are not synchronized. That means, any number of threads which wants to perform read operations on the map can enter into the map without waiting for the lock. Only update operations need segment level lock. Read operations don’t need any type of lock.

3. How many threads can enter into a map at a time?

Whatever may be the operation, only one thread can enter into a synchronized HashMap and Hashtable at any moment of time. Other threads have to wait for the lock.

On the other hand, minimum 16 threads can perform update operations on ConcurrentHashMap at a time and any number of threads can perform read operations at a time without waiting for the lock.

4. Null Keys And Null Values

Synchronized HashMap allows one null key and any number of null values.

HashTable and ConcurrentHashMap doesn’t allow even a single null key and null values.

*Q19. ArrayList vs LinkedList?*

ArrayList and LinkedList are two commonly used classes in Java that implement the List interface. Both maintain insertion order and allow duplicate elements, but they differ in memory structure, data access, and performance for insertion and deletion operations.

- ArrayList is based on a dynamic array, while LinkedList uses a doubly linked list
- ArrayList provides faster random access, whereas LinkedList is efficient for frequent insertions and deletions
- Both are part of the Java Collections Framework and support generic data storage

# ArrayList

ArrayList is a class in Java Collections Framework that stores elements in a sequential manner and automatically grows in size when needed. It is widely used for fast data retrieval and managing ordered collections of elements.

- Allows storing elements of the same or different data types using generics
- Supports index-based operations like searching, updating, and accessing elements
- Maintains insertion order of elements during storage and retrieval

import java.util.ArrayList;

public class GFG{
    
    public static void main(String[] args) {

        ArrayList<String> list = new ArrayList<>();

        list.add("Java");
        list.add("Python");
        list.add("C++");

        System.out.println(list);
        System.out.println("Element at index 1: " + list.get(1));
    }
}

Output - [Java, Python, C++], Element at index 1: Python

# LinkedList

LinkedList is a class in Java Collections Framework that stores elements as interconnected nodes instead of a continuous memory structure. It is mainly used when frequent insertion and deletion operations are required.

- Implements both List and Deque interfaces in Java
- Allows efficient insertion and deletion of elements from both ends
- Maintains insertion order and supports duplicate elements

import java.util.LinkedList;

public class GFG{
    public static void main(String[] args) {

        LinkedList<String> list = new LinkedList<>();

        list.add("Java");
        list.add("Python");
        list.add("C++");

        System.out.println(list);
        System.out.println("First element: " + list.getFirst());
    }
}

Output - [Java, Python, C++] -> First element: Java

*Q20. HashSet vs LinkedHashSet vs TreeSet?*

In Java, HashSet, LinkedHashSet, and TreeSet are implementations of the Set interface, which store unique elements only. While all three prevent duplicate entries, they differ in ordering, internal data structure, and performance.

