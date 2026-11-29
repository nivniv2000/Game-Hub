# Game Hub

A modular desktop gaming application built with C# and Windows Forms, featuring two interactive mini-games: Mastermind and Guess the Number.

Originally developed as an academic Object-Oriented Programming (OOP) assignment focused on Mastermind, the project was independently extended into a multi-game application.

## Games

### Mastermind
- Guess a randomly generated color combination.
- Receive feedback on correct colors and positions.
- Solve the combination within a limited number of attempts.

### Guess the Number
- Guess a randomly generated number within a configurable range.
- Receive feedback indicating whether each guess is too high or too low.
- Find the secret number within a limited number of attempts.

## Technical Highlights

- **Object-Oriented Programming:** Encapsulation, abstraction, and class-based design.
- **Generic Programming:** Generic classes for reusable game logic.
- **Delegates:** Usage of `Func<T>` for flexible random value generation.
- **Event-Driven Programming:** Interactive GUI using Windows Forms event handlers.
- **Modular Architecture:** Separate projects for each game and the central application.
- **Input Validation:** Handling invalid inputs and out-of-range values.

## Project Structure

| Module | Responsibility |
|---|---|
| GameHub | Main application and game selection |
| Ex05.MasterMindWin | Mastermind game logic and user interface |
| GuessTheNumber | Number guessing game logic and user interface |

## Technologies

- C#
- .NET Framework 4.7.2
- Windows Forms
- Visual Studio
- Git & GitHub

## My Contribution

The original Mastermind game was developed collaboratively as part of an academic assignment.

Beyond the original requirements, I independently:

- Designed and implemented the Guess the Number game.
- Developed the central Game Hub application.
- Integrated both games into a single desktop application.
- Extended the original assignment into a modular multi-game solution.

## Getting Started

### Prerequisites

- Windows
- Visual Studio with the .NET desktop development workload
- .NET Framework 4.7.2 Developer Pack

### Running the Application

1. Clone this repository:

   `git clone https://github.com/nivniv2000/Game-Hub.git`

2. Open the solution file in Visual Studio.
3. Set `GameHub` as the startup project.
4. Build and run the solution.

## Project Background

Developed as part of a B.Sc. in Computer Science at the Academic College of Tel Aviv-Yaffo, with additional independent development beyond the academic requirements.
