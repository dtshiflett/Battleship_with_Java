# Battleship – Java Command-Line Game
![Battleship Java Command-Line Game](assets/battleship-thumbnail.png)

A Java command-line implementation of the classic Battleship
strategy game, featuring two-player gameplay, configurable
ship placement rules, coordinate validation, and game-state
management.

I developed this project to refresh and expand my Java
programming skills, explore object-oriented design, and
practice software refactoring and separation of concerns.

## Features

- **Two-player gameplay:** Players take turns placing ships
  and targeting their opponent's fleet.
- **Game-board management:** Maintain independent 10×10
  game boards for each player.
- **Ship placement:** Manually position five ships using
  start and end coordinates.
- **Configurable rules:** Allow or restrict adjacent ship
  placement based on player preference.
- **Input validation:** Validate coordinate formatting,
  board boundaries, and ship placement.
- **Game-state tracking:** Track shots, hits, misses,
  sunk ships, and victory conditions.
- **Console rendering:** Display the player's fleet and
  the opponent's board with unhit enemy ships hidden.
- **Turn management:** Visually clear the console between
  player turns to conceal the opponent's ship positions.
- **Exit handling:** Allow players to quit at any input prompt.

## Technologies and Concepts

- Java
- Object-oriented programming (OOP)
- Two-dimensional arrays
- Enumerations
- Algorithmic thinking
- Game-state management
- Custom exceptions and exception handling
- Input validation
- Separation of concerns
- Code refactoring
- Javadoc documentation
- IntelliJ IDEA
- AI-assisted software development
- Git and GitHub

The application is implemented using the Java standard
library without third-party runtime dependencies.

## Getting Started

### Prerequisites

- JDK 17 or later
- Git (optional, for cloning the repository)
- IntelliJ IDEA or another Java-compatible IDE (optional)

### Installation

Clone the repository:

```bash
git clone https://github.com/dtshiflett/Battleship_with_Java.git
cd Battleship_with_Java
```

### Running from the Command Line

Compile the Java source files:

```bash
javac -d out src/main/java/com/battleship/Main.java src/main/java/com/battleship/GameBoard.java src/main/java/com/battleship/Ship.java src/main/java/com/battleship/Coordinate.java
```

Run the application:

```bash
java -cp out battleship.Main
```

### Running from IntelliJ IDEA

1. Open the repository as a project.
2. Configure the project SDK.
3. Locate `Main.java`.
4. Run the `main()` method.
5. Follow the prompts in the console.

## How to Play

### 1. Configure Game Rules

Choose whether ships may be placed adjacent to one another.

### 2. Place Your Fleet

Each player places five ships on a 10×10 game board.

| Ship | Size |
|------|------|
| Carrier | 5 cells |
| Battleship | 4 cells |
| Cruiser | 3 cells |
| Submarine | 3 cells |
| Destroyer | 2 cells |

Enter the start and end coordinates for each ship.

For example, to position a five-cell ship:

```text
A1 A5
```

### 3. Begin the Battle

Players alternate turns, entering a coordinate to target
a position on their opponent's board.

For example:

```text
C7
```

The application reports whether the shot is a hit or miss
and whether a ship has been sunk.

### 4. Win the Game

The first player to sink all five opposing ships wins.

Enter `q`, `exit`, or `quit` at any input prompt to exit
the application.

## Application Design

The application separates game-board management, ship
representation, coordinate handling, and gameplay control
into distinct classes.

### Project Structure

```text
src/main/java/com/battleship/
├── Main.java
├── GameBoard.java
├── Ship.java
└── Coordinate.java
```

### Class Responsibilities

| Class | Responsibility |
|-------|----------------|
| `Main` | Application entry point, game setup, console interaction, turn progression, and gameplay coordination. |
| `GameBoard` | Board representation, ship placement, cell states, board rendering, and game-over detection. |
| `Ship` | Ship types, occupied coordinates, hit tracking, and sunk status. |
| `Coordinate` | Coordinate representation, parsing, and conversion between player input and array indices. |

### Design Considerations

- Separate domain objects represent individual game concepts.
- Two-dimensional arrays provide a natural representation
  of the game board.
- Enumerations represent ship types and board cell states.
- Input validation helps prevent invalid game operations.
- Smaller, focused methods improve readability and
  maintainability.
- Separating game-state management from top-level gameplay
  coordination provides a foundation for automated testing
  and future extensions.

## Development Approach

This project was developed incrementally, beginning with
core gameplay functionality and progressing through
validation, configurable rules, and code refactoring.

The development process focused on:

- Breaking complex problems into manageable components.
- Representing game concepts through object-oriented design.
- Improving code readability and maintainability.
- Identifying edge cases and validating user input.
- Documenting class and method responsibilities.
- Preparing the codebase for automated testing.

## AI-Assisted Development

As part of this project, I experimented with AI-assisted
refactoring tools in IntelliJ IDEA.

I used AI assistance to:

- Identify opportunities to simplify existing logic.
- Break larger methods into smaller, focused methods.
- Explore improvements to code readability and organization.

This experience provided an opportunity to explore how AI
tools can support an existing software development workflow.

Future development may include further experimentation with
Claude Code and OpenAI Codex for code analysis, automated
test generation, defect identification, and architectural
improvements.

## Lessons Learned

### Object-Oriented Design

Representing ships, coordinates, and game boards as separate
objects helped organize the application around its core
responsibilities.

### Separation of Concerns

Separating game-state management from top-level gameplay
coordination makes the application easier to understand,
maintain, extend, and eventually test.

### Algorithmic Problem-Solving

Ship placement, coordinate conversion, hit detection, and
game-state transitions provided practical opportunities to
work with two-dimensional arrays and conditional logic.

### Refactoring

Breaking larger methods into smaller methods with focused
responsibilities improved code readability and established
a foundation for future development.

## Testing

Automated unit testing is planned for a future development
phase.

Planned test coverage includes:

- Coordinate parsing and boundary validation
- Ship placement and adjacency rules
- Ship hit and sunk-state tracking
- Board-state transitions
- Victory detection
- Invalid input and edge cases

## Planned Enhancements

### Code Quality and Testing

- [ ] Add automated unit tests using JUnit
- [ ] Expand boundary-condition and edge-case testing
- [ ] Further separate console rendering from game logic
- [ ] Improve validation and exception handling
- [ ] Introduce Maven or Gradle for build management
- [ ] Configure continuous integration using GitHub Actions

### Gameplay

- [ ] Add a computer-controlled opponent
- [ ] Implement automated ship placement
- [ ] Implement randomized computer targeting
- [ ] Introduce strategy-based targeting algorithms
- [ ] Add configurable difficulty levels
- [ ] Enhance console rendering with ANSI colors

### AI-Assisted Development

- [ ] Explore Claude Code and OpenAI Codex
- [ ] Experiment with AI-assisted test generation
- [ ] Evaluate AI-assisted code reviews and refactoring
- [ ] Document lessons learned from AI-assisted development

## Author

**Danyell Shiflett**

[GitHub](https://github.com/dtshiflett) | [LinkedIn](https://www.linkedin.com/in/danyell-shiflett/)
