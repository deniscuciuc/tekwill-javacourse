# Java Fundamentals at Tekwill Academy

This repository collects my homework, experiments, and course project from the Java Fundamentals course at Tekwill Academy. The examples range from short programs that practice a single concept to a multiple-choice quiz game.

## Where to start

| Folder | What you’ll find |
| --- | --- |
| [Homeworks](Homeworks/) | Assignments organized by lesson. Start with [Hello Java World](Homeworks/hellojavaworld/), then explore [loops](Homeworks/lesson7homework/), [arrays](Homeworks/lesson8homework/), [classes](Homeworks/lesson15homework/), and [string processing](Homeworks/lesson17homework/). |
| [Practice](Practice/) | Standalone experiments with Java libraries and programming techniques, including database access, networking, and concurrency. |
| [Project](Project/) | A quiz game based on *Who Wants to Be a Millionaire?* with Romanian questions and prompts. |
| [CoursePractice](CoursePractice/) | IntelliJ IDEA project metadata. The exercise source files are in Homeworks and Practice. |

## Run a homework exercise

Each exercise has its own entry point. For example, [ReverseInteger.java](Homeworks/lesson7homework/ReverseInteger.java) reads a positive integer and reverses its digits. With JDK 11 or later, run it from the repository root:

```sh
java Homeworks/lesson7homework/ReverseInteger.java
```

Enter `1234` to see the digits in reverse order.

## Explore the practice projects

- [Object-oriented programming](Practice/OOP/) covers inheritance, method overriding, and interfaces.
- [File handling](Practice/IOSavingData/) shows how to read, write, and serialize data.
- [Networking](Practice/Ports/) and [threads](Practice/Threads/) include chat clients and synchronization examples.
- [JDBC](Practice/JDBC/) connects to a local MySQL database named `company`. Set your own local connection details before running it. [JUnit](Practice/Junit/) pairs a calculator with unit tests.
- [JavaFX](Practice/JavaFX/) demonstrates desktop interfaces. [LearnSpringBoot](Practice/LearnSpringBoot/) is a journal application using Spring Boot, Thymeleaf, and H2.

For examples with a `pom.xml`, open that folder as a separate Maven project.

## Play the quiz

Open [Project/pom.xml](Project/pom.xml) in a Java IDE, select JDK 17, and let Maven load the dependencies. Run [WhoWantsToBeMillionaireApp.java](Project/src/main/java/com/example/whowantstobemillionaire/WhoWantsToBeMillionaireApp.java).

The current entry point starts the [console game](Project/src/main/java/com/example/whowantstobemillionaire/ConsoleGame.java). Type A, B, C, or D to answer each question. A correct answer adds points and advances to the next level. A wrong answer ends the game.

The project also contains JavaFX screens and controllers for player registration, gameplay, and the win and loss screens. Those are separate from the active console flow.
