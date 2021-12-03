Instance variables are non-static variables that are declared outside of any method, constructor, or block in a class.
- Since instance variables are declared in a class, they are created when a class object is created and destroyed when the object is destroyed.
- Instance variables can be accessed using access specifiers. If no access specifier is specified, the default access specifier will be used.
- It is not necessary to initialize the instance variable.
- Instance Variables can only be accessed by creating objects.

![INSTANCE-var](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20191113121956/TypesofVariableInC.png)

```
class Example
{
    static int a; // static variable
    int b;        // instance variable
}
```