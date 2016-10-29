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
