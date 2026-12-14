# Car Racing

A 2D arcade racing game for Windows, built in Visual Basic .NET with Windows Forms. Dodge the oncoming cars for as long as you can; the road speeds up as your score grows, and your best scores are saved to a SQL Server leaderboard.

<!-- Add a gameplay screenshot here: ![Gameplay](docs/gameplay.png) -->

## Features

- Steer left and right with the **arrow keys** to avoid three enemy cars
- +1 point for every car you pass; the game gets faster at 10, 20 and 35 points
- Pause, continue, replay and exit buttons
- Main menu, player-name screen and game-over screen
- **Leaderboard** – your name and score are stored in a SQL Server table and shown in the score history

## Tech stack

| Part | Technology |
| --- | --- |
| Language | Visual Basic .NET |
| UI | Windows Forms (timers for game loop and movement) |
| Data | SQL Server via ADO.NET (`SqlConnection`) |
| Graphics | Sprites edited in Photoshop |
| IDE | Visual Studio |

## Running it

1. Open `Car_racing/car_racing/car_racing.sln` in Visual Studio.
2. For the leaderboard, create a table `rank (name NVARCHAR(50), score INT)` in SQL Server and update the connection string in `SQL_Control.vb`.
3. Press **F5** to build and run.

## Author

Andrei Zaharia · [LinkedIn](https://www.linkedin.com/in/andrei-z-bb2694217/) · [GitHub](https://github.com/andreiz98)
