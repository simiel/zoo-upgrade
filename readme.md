# Zoo Upgrade - Java Capstone Project

This project is my capstone for the Coursera "Programming in Java" course. It demonstrates object-oriented programming concepts, Java serialization, file I/O, and menu-driven user interaction.

## Features

- **Animal Classes:** Includes `Tiger`, `Penguin`, and `Dolphin` classes, each with unique properties and behaviors.
- **Interfaces:** Demonstrates use of interfaces for animal actions (`Walk`, `Swim`, `Eat`).
- **Serialization:** Save and load animal objects to and from files (`tiger.txt`, `penguin.txt`, `dolphin.txt`).
- **Custom toString():** Each animal class overrides `toString()` for human-readable output.
- **Menu System:** Interactive menu to save and load animal data.
- **Exception Handling:** Robust error handling for file operations.

## Screenshots

![Code Demo](shot.png)
![Workspace Demo](shot2.png)

## How to Run

1. Clone the repository:
   ```zsh
   git clone https://github.com/simiel/zoo-upgrade.git
   cd zoo-upgrade
   ```
2. Compile the source files:
   ```zsh
   javac src/*.java
   ```
3. Run the program:
   ```zsh
   java -cp src Main
   ```

## Project Structure

```
src/
    Animal.java
    Dolphin.java
    Eat.java
    Main.java
    Penguin.java
    Swim.java
    Tiger.java
    Walk.java
tiger.txt
penguin.txt
dolphin.txt
```

## Course

This project was completed as part of the [Programming in Java](https://www.coursera.org/learn/programming-with-java) course on Coursera.

## License

This project is for educational purposes.

---
