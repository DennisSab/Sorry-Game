# Sorry! Board Game (Java Swing, MVC)

A two-player desktop version of the **Sorry!** board game, written in Java with a Swing GUI.
It was my individual project for **CS-252 Object-Oriented Programming** at the University of Crete (Computer Science Department).

![Game board in the middle of a game](docs/screenshot.png)

## What it does

- 16x16 board with Start, Home, Safety Zones and slides, for a **red** and a **yellow** player (2 pawns each).
- A shuffled deck of **44 cards** (1, 2, 3, 4, 5, 7, 8, 10, 11, 12 and Sorry!), reshuffled when it runs out.
- Click the deck to draw a card. The pawns move on the board and the info box shows whose turn it is.
- Card rules from the course brief: start a pawn with 1 or 2, move backwards with 4 and 10, split a 7 between two pawns, swap with 11, bump an opponent back to Start with Sorry!, draw again with 2, 8 and 12.
- Slides, bumping pawns back to Start, Safety Zones and a win message when both pawns reach Home.

> **Note:** when a card gives the player a choice (which pawn, which move), the game asks in the **terminal** where it was started, so run it from a console and keep the console visible. See [Known issues](#known-issues).

## Architecture

The project follows the **Model-View-Controller** pattern that the course asked for.

```
Project/src/mvc/
├── controller/Controller.java   # entry point (main), turns, deck, button listeners
├── model/
│   ├── card/                    # Card interface + NumberCard hierarchy (one class per special card)
│   ├── Deck/Deck.java           # builds and shuffles the 44 cards
│   ├── player/                  # Player, PlayerColor
│   ├── pawn/Pawn.java
│   └── turn/Turn.java           # whose turn it is
├── view/
│   ├── View.java                # Swing JFrame: board, pawns, cards, info box, move logic
│   └── JLayeredPaneExtension.java  # panel with background image
└── images/                      # board, card and pawn images (loaded from the classpath)
```

- **Model:** cards use an interface (`Card`) and a class hierarchy (`NumberCard` -> `NumberOneCard`, `NumberSevenCard`, `SorryCard`, ...). `Deck` creates and shuffles them, `Turn` switches players.
- **Controller:** creates the model and the view, listens to the "draw card" button and decides when a player plays again (cards 2, 8, 12).
- **View:** draws the board with `JLayeredPane` and moves the pawn `JLabel`s.

The UML class diagram is in [`Project/Phase2UML.png`](Project/Phase2UML.png) and the design report in [`Project/report.docx`](Project/report.docx).

## Tech stack

Java (tested with JDK 21), Swing/AWT, IntelliJ IDEA project. No external libraries.

## Build and run

You need a JDK (11 or newer). From the repository root:

```bash
cd Project
mkdir -p out
javac -d out $(find src -name '*.java')
cp -r src/mvc/images out/mvc/
java -cp out mvc.controller.Controller
```

Or open the `Project` folder in IntelliJ IDEA and run `mvc.controller.Controller`.

How to play: click the card deck ("Receive Card") to draw. If the game needs a choice, type the number it asks for in the terminal and press Enter.

## Known issues

This is a course project and some parts are not finished. The open problems are tracked in [GitHub Issues](../../issues), for example:

- Pawn choices are read from the terminal (`Scanner`) instead of the GUI, which also freezes the window while it waits.
- The Fold button has no action yet.
- Most game rules live inside `View.java` instead of the model, so the model classes are thin.
- Cards 3 and 7 may not follow every rule of the brief.

## What I learned

- Designing a class hierarchy and interfaces before coding (UML, javadoc with pre/post-conditions).
- Building a Swing GUI with layered panes, images and event listeners.
- Why keeping game logic out of the view matters: putting it in `View` made the code long and hard to test, which is the first thing I would refactor.
