# Setup Assignment

The goal of this assignment is to get you through the technical requirements of the assignments of this course. You will not be graded for this assignment. 

Assignments should be submitted through the [Submission System](http://submit.cs.biu.ac.il).



## Install Java

Install the Java Development Kit (JDK). 
This year, we will use the most recent Java version, which is Java 19.
Download the installation file from [here](https://www.oracle.com/java/technologies/downloads/) and run it.

We have prepared a detailed [technical guide](https://docs.google.com/document/d/1L5ryhn8VO73n19YRb6iNMXXYl0vDo0m84YIN3_Rd3Ao/edit?usp=sharing) 
(from previous years) with general things you should probably know, especially when working from Windows. Have a look.
In addition, Ayal Klein (TA of the course in 2020) prepared very useful [videos](https://www.youtube.com/watch?v=Sr8iEftSWfI&list=PLtQ-fYSVAsxrvXVIKUtriFwz53Pn1N1m-&index=1)
 in hebrew, explaining how to install JDK 13 (we will use JDK 19) and some other stuff. 

## Make sure that your installation is working

Open up a terminal window, and issue the following commands:

```
java -version

javac -version
```

You should see output similar to:
```
java version "19.0.2" 2023-01-17
Java(TM) SE Runtime Environment (build 19.0.2+7-44)
Java HotSpot(TM) 64-Bit Server VM (build 19.0.2+7-44, mixed mode, sharing)
```

and
```
javac 19.0.2
```

## Write, Compile and Run a simple program

1. Create a file named `HelloWorld.java`
2. Enter the following content:
```java
/**
 * @author Someone
 */
public class HelloWorld {
   /**
    * This is a traditional demo class to demonstrate how to
    *  write, build and run a Java program.
    *
    * @param args command line arguments.
    */
    public static void main(String[] args) {
        for (int i = 0; i < 5; i++) {
            System.out.println("Hi");
        }
    }
}
```
3. Compile the program using: `javac HelloWorld.java`
4. Verify that a corresponding `HelloWorld.class` file is created.
5. Run the compiled program: `java HelloWorld`

You should see the output
```
Hi
Hi
Hi
Hi
Hi
```

## Coding Style 

Please follow [[CodingStyle]] to learn about coding conventions that we'll use during the course. 


## Install Ant 

Ant is a Java library and command-line tool that help building software. We will use it to compile, run and verify coding style using Ant. 

Please follow [[Installing Ant]] for installing ant on your computer. 


## Make sure you understand the Submission Instructions

Please read the general [[Submission Instructions]] for the course. 
You must fully understand and follow these instructions for every assignment in this course.
Now is a good time to carefully read it and to follow the instructions provided there. 
