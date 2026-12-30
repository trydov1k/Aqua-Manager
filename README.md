# Aqua Manager

**English** · [Русский](README.ru.md) · [Download for Windows](https://github.com/trydov1k/Aqua-Manager/releases/latest/download/AquaManager.exe) · [All releases](https://github.com/trydov1k/Aqua-Manager/releases)

One tank, one guppy and **150 coins**. Buy a goldfish now and you’ll have nothing left for food until the first payout. Pick two swordtails instead and you’ll have 10 coins to spare. How would you start?

Aqua Manager is an aquarium management game I built with C# and Windows Forms as my final project for a course on the fundamentals of C# programming.

## Getting started

Download [AquaManager.exe](https://github.com/trydov1k/Aqua-Manager/releases/latest/download/AquaManager.exe) and run it on Windows 10 or 11. The release includes the runtime. The game interface is in Russian. Press **F1** to open the tutorial.

## Fish and income

Fish in all your tanks earn coins every **20 seconds**. More expensive fish earn more, but they also get hungry faster.

| Species | Price | Coins per 20 seconds |
| --- | ---: | ---: |
| <img src="AquaManager/AquaManager.Presentation/Resources/Fish/Guppy.png" width="48" alt=""> Guppy | 40 | 5 |
| <img src="AquaManager/AquaManager.Presentation/Resources/Fish/SwordsMan.png" width="48" alt=""> Swordtail | 70 | 8 |
| <img src="AquaManager/AquaManager.Presentation/Resources/Fish/Angelfish.png" width="48" alt=""> Angelfish | 100 | 12 |
| <img src="AquaManager/AquaManager.Presentation/Resources/Fish/Goldfish.png" width="48" alt=""> Goldfish | 150 | 20 |

Each tank holds up to six fish. Feeding costs **5 coins per fish** and a water change costs **30 coins**. In dirty water, fish get hungry twice as fast. If cleanliness reaches zero, every fish in that tank dies.

Name new fish and tanks in the shop. Remember to check on your other tanks as you expand. Fish keep getting hungry even when you’re looking at a different tank.

## Controls

| Keys | Action |
| --- | --- |
| ← / → · A / D | Switch tanks |
| Q | Feed all fish in the current tank |
| E | Enter feeding mode |
| R | Enter removal mode |
| 1–6 | Select a fish in the active mode |
| F | Change the water |
| Space | Open the shop |
| Esc | Open the menu |
| F1 | Replay the tutorial |

Use the menu to save your game in a named slot, load an earlier save or delete a slot.

## Build and test

To build from source, use Windows and the .NET 10 SDK. Run these commands from the repository root.

```sh
dotnet build AquaManager/AquaManager.slnx
dotnet test AquaManager/AquaManager.Tests
dotnet run --project AquaManager/AquaManager.Presentation
```

- [AquaManager.Domain](AquaManager/AquaManager.Domain) — game rules, income calculations and JSON saves.
- [AquaManager.Presentation](AquaManager/AquaManager.Presentation) — Windows Forms UI, fish movement and controls.
- [AquaManager.Tests](AquaManager/AquaManager.Tests) — NUnit tests for the game logic and UI models.

[Original design notes](Analitic.md) · [Development plan](Plans.md) (both in Russian)

Created by · [trydov1k](https://github.com/trydov1k)
