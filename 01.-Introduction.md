# Introduction

## Why Scala?

Scala is a hybrid language, meaning that it can use both the OO (object-oriented) 
approach
(which is more performant but prone to errors, e.g. when multiple processes modifies the same data),
or use the FP (functional programming)
approach which is more readable and reusable (more on this later). 
Here are the different approaches between FP and OO. Don't worry if some of these don't make sense yet.

|           |    OO    |    FP    |
| --------- |-----------|----------|
| Code structure | Classes and subclasses | Functions |
| Abstraction    | Classes and subclasses | Types and higher order functions |
| Error handling | Exceptions, try-catch | controlled at the type level |
| Data structure | Mutable | Immutable |
| Composition    | Inheritance | Mathematics |

Scala code is translated to bytecode that runs on JVM, just like Java (Java uses `javac` to compile
to bytecode, Scala uses `scalac`). So in fact, you can use any Java library in Scala, because they
are both compiled to bytecode. You can even add java codes into your Scala project, and the compiler
`scalac` will recognise them as Java and compile them accordingly. 

Perhaps the most important difference between Java and Scala is that functions are first-class objects,
which means that functions can be passed as a parameter or return value, and stored in a variable.

## REPL

Scala REPL (Read-Eval-Print-Loop) is an interpreter for Scala code snippets, as in you can write 
simple lines like `1+2` to see how it gets evaluated in Scala. You can run the Scala interpreter
by installing and running `scala` BUT since we are going to be using `sbt` (see installation
notes on the repository's README), we can instead use `sbt console` which starts the REPL 
within an sbt project, giving access to all code and dependencies in the project.

**NOTE** calling `sbt console` (or `sbt`) in a directory will create a project in that directory
if one doesn't already exist, meaning that it will create two directories: `project` and `target`.
It is probably a good idea to create a directory for a project yourself, and then go in there
before calling `sbt` or `sbt console`.

## First `sbt` project

To create a project quickly, we can use the templates on https://github.com/foundweekends/giter8/wiki/giter8-templates.
Specifically we are going to use the hello world template:
```
$ sbt
sbt > new scala/hello-world.g8
```
It is going to prompt you to enter a name:
```
A template to demonstrate a minimal Scala application
name [Hello World template]: 
```
where you can just press enter to use the default name (`hello-world-template`)
Once this is done, it'll shut down `sbt`. There should now be a new folder called
`hello-world-template`. Go into it and run `sbt`. The prompt should now be
```
sbt:hello-world >
```
signifying that you indeed loaded the hello world project.
Typing `compile` followed by `run` will compile and then run, printing "Hello, World!"
on the console.

## Modifying the code

My setup is to use Visual Studio Code to browse the files in the project, calling `code .` 
inside the `hello-world-template` directory. You shouldn't need to install anything
because it comes with WSL. The directory structure should look something like the following
picture:

![image](https://user-images.githubusercontent.com/5953262/181925802-c0524257-aaba-4157-8dff-0fb373680608.png)

The important files are `build.sbt`, which is a heavily commented file that contains instruction on how
the Scala program is built, and the `src\main\scala` folder which contains `Main.scala`, your source code:
```scala
object Main extends App {
  println("Hello, World!")
}
```
We can rewrite this into a format more familiar to you, if you're coming from Java:

```scala
object Main {
  def main(args: Array[String]){
    println("Hello, Everyone!")
  }
}
```
Think of `object` as a `Class`, and `def` defining a function (instead of `public static void`). If you remove
the `Array[String]` argument, the code won't compile either, just like how a Java main function requires
`String[] args`. 

On that note, you don't actually need to recompile the project every time on `sbt`. You can just type run after you make
changes to the source code. `sbt` will detect any changes and compile accordingly.

Moving on, there's a lot more folders and files in the project directory besides `build.sbt` and `Main.scala`, but
at this point we don't have to worry about them. Here is an image
from the book that shows you how complex the structure is. 

![image](https://user-images.githubusercontent.com/5953262/181926009-0150d15e-fb93-4c73-8642-416afd476f4b.png)





