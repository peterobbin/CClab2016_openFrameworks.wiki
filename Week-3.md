### Object Oriented Programming 

#### C++ project structure

All program is a large collection of functions. 

![C++ program](http://openframeworks.cc/ofBook/images/cplusplus_basics/images/program-anatomy.png)

source: [ofBook: C++ basics](http://openframeworks.cc/ofBook/chapters/cplusplus_basics.html)

#### What does a function look like?

A function that returns a value or an object:

```
int calculateArea(float width, float height){
	float = width * height;
 	return area;
}
```

A function that does not return anything:

```
void setup()
{
  // do something
}
```

A basic openFrameworks program will have these functions, familiar right?

```
void ofApp::setup(){
  // do something
}
void ofApp::update(){
  // do something
}
void ofApp::draw(){
  // do something
}
```

#### Overview of the structure of a class

Header file can have everything, just like processing:

```
// class definition
class example 
{
// public functions
public:
    void setup(){
       //do something
    };
    void update(){
       //do something
    };
    void draw(){
       //do something
    };
};
```

Using `.h`/`.hpp` file and `.cpp` file separately can make your class more clear! Don't forget to include your  ```.h``` file in your ```.cpp``` file!

example.h:

```
// class definition
class example 
{
// public functions
public:
    void setup(){
       //do something
    };
    void update(){
       //do something
    };
    void draw(){
       //do something
    };
    float mNumber;
};
```

example.cpp:

    #include "example.h"
    void example::setup(){
       //do something
    };
    void example::update(){
       //do something
    };
    void example::draw(){
       //do something
    };
Why are we doing `example::setup()` in cpp file? Because we want to tell the compiler that the this function is belong to the example class. "Why can't they be associated automatically?", because you can have more than one class in your `.h` file and so as the `.cpp` file!

#### A handy member function called "Constructor"

A class **constructor** is a special member function of a class that is executed whenever we create new objects of that class. A constructor will have exact same name as the class and it does not have any return type at all, not even void. Constructors can be very useful for setting initial values for certain member variables. [Source](https://www.tutorialspoint.com/cplusplus/cpp_constructor_destructor.htm) A typical usage of constructor might look like this.

example.h:

```
// class definition
class example 
{
// public functions
public:
    void setup(){
       //do something
    };
    void update(){
       //do something
    };
    void draw(){
       //do something
    };
    
    // constructor here
    example();
    float mNumber;
};
```

example.cpp:

```
#include "example.h"
// constructor is initialized in here
example::example(){
}

void example::setup(){
   //do something
};
void example::update(){
   //do something
};
void example::draw(){
   //do something
};
```

Using a constructor can help you to assign initial values to your objects. Like this:

```
example::example( float important_number) {
   cout << "this class is being created" << endl;
   mNumber = important_number;
}
```

There is a constructor that does the same thing with different syntax:

```
example::example( float important_number): mNumber(important_number){
   cout << "this class is being created" << endl;
}
```

If you have more than one parameter and objects. Constructor got you covered.

```
example::example( float important_number, float useless_number): mNumber(important_number), mLuckyNumber(useless_number){
   //...
}
```

#### How to use a class in your main app?

##### #include

In order to use the class and its functions. We need to have the tell the app that we are using them. So the first thing we want to do is include the `example.h` file in your main app `.h` file - like the `ofApp.h`. Just include your class doing `#include "example.h"`

##### `example.mNumber` or `example.setup()`

Access a variable or a function is easy. Use `.` after class name to access the variable, so as the function. In order to distinguish between variable a function. We need `()` to be added after a function, it is prepared for taking arguments even though we are using none.

#### What is `#pragma once ` ???

You probably noticed that `#pragma once` is literally being used in every single header files. 

> In the C and C++ programming languages, #**pragma once** is a non-standard but widely supported preprocessor directive designed to cause the current source file to be included only **once** in a single compilation. - Wikipedia

If you don't have it in your program. The program will probably still work. However, if the header file is include somewhere like a precompiled header file, the header file might get sourced by both the precompiled header and the it self, causing an error.

#### Practice

Let's write a simple particle system in openFrameworks!









