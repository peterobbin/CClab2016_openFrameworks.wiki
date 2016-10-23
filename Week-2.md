### Setting up the environment 
#### PC
1. Install Visual Studio Community 2015
2. Install Add-on to support openFrameworks
3. Download latest oF(0.9.4) for VS2015 from their website.
4. open the empty example in ```OF_ROOT/examples/empty```project by clicking on the .sln file. (This is called solution file)

#### MAC
1. Install Xcode 8
2. Download latest oF(0.9.4) for Xcode from their website.
3. open the empty example project in ```OF_ROOT/examples/empty``` by clicking on the .xcodeproj file.

### Getting used to the environment  
#### Editor
This is where you write your code. Like processing main window.
#### Project Files Manager
This is where your project files will be. To be noticed that these are just a reference to your files (Especially in visual studio). If you add a new file in Finder/Explorer, they won’t show up in here. 
#### Console/Debug Window
This is where the program will spit out things. 
#### Build/Run (Build/Debug)
##### What does building mean?
Everything in a computer is represented by a series of 1's and 0's (which themselves represent high and low voltages on transistors, but that's a topic for another time). When the computer runs a program, the program itself is made of a bunch of 1's and 0's.
However, since we still need humans to write our programs, putting everything in 1's and 0's (called machine language) would be very difficult. So we made higher level languages like Java and C# to write code in. These languages look a lot more like English, so they're a lot easier to write and maintain.
When you compile code, the compilor (usually another program) takes the program the human wrote, and converts it into the program the computer can understand (i.e. converts from Java to machine language). The very short version could be, yes, compile means to make the code executable.
[Source](https://www.reddit.com/r/explainlikeimfive/comments/233dq5/eli5_what_does_it_mean_to_compile_code/)
##### Build/Debugging
You have to build first. Even if you run debug, the IDE will build it and then start the app.
Building the project does not mean starting the application. Debugging means: first, building the application; then start the application; while the application is running, spitting out useful  information for you to know if there’s something wrong. 

##### Do it in PC
* Build -> Build Solution [F7]
* Debug -> Start debugging [F5]

##### Do it in MAC
* Product -> Build [CMD + B]
* Product -> Run [CMD + R]

#### Now run the project to see if everything works

### Practice

Before we upload our code, we need to learn the concept of `.gitignore`:

> gitignore - Specifies intentionally untracked files to ignore 

[git-scm.com](https://git-scm.com/docs/gitignore)

As you compile your openFrameworks project, there's a lot of files that don't need be track and uploaded to Github, for example your executables( .app or .exe). So we need to tell Git to ignore all this unnecessary files. The easiest way to get related .gitignore file is to look it up on oF [github root folder](https://github.com/openframeworks/openFrameworks/blob/master/.gitignore). Create your own .gitignore and then copy those lines in there. Be should to put this file in your project root folder!

Ok. Let’s write a simple openFrameworks program. From creating this app from scratch, we will cover the following basics:

* Declaring your variables and functions in the .h header file
* of[function name] for calling openFrameworks functions
* use ofVec2f vector to store x and y information
* making variable before hand makes your coding experience easier
* printing out stuff in your console, making it easy to understand
* mouse interaction

### Firmata

Using Firmata just as easy as using it inside processing. Connect your stuff following the schematics. Load the standardFirmata project onto your Arduino. Open openFrameworks example under `examples\communication\firmataExample\` . Check the code and change the port to your Arduino port (important).

![Arduino Schematics](https://github.com/openframeworks/openFrameworks/raw/master/examples/communication/firmataExample/firmataExample.png)

### Homework

1. Creating your simple openFrameworks program, it must be
   * Interactive (button press, mouse click, etc.)
   * Use at least 8 or more different openFrameoworks functionalities
   * Print out stuff 
2. As usual. Push your changes to Github, write a README.md about your project. 

