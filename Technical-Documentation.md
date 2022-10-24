# Overview
## Purpose
The purpose of this section is to provide an overview of the technical standards of the project.
## Scope
To deliver a 5-10 minute game experience with multiple stages linked by still image cutscenes to develop the story of the game.
## Technical Challenges
As the game is demonstration focused, it should be able to reset when left idle. This may come inherently due to the design.

The game should be understandable on how to play at first glance or within the first minute of play.
# Tech Design
## Design Patterns
[Observer Pattern](https://refactoring.guru/design-patterns/observer)
The command list is heavily focused on this design pattern. Objects are subscribed to the message which the game controller sends out (through the command list), responding appropriately to what is received. The level itself can receive command messages like a change in speed to mass update the speed without the need for iterating through them.
[Factory Pattern](https://refactoring.guru/design-patterns/factory-method)
The game controller uses the factory design pattern for the handling of objects within the game. New objects are created by the controller, which allows it to keep a reference to it. This is primarily used for functionality like the checkpoint system which takes a snapshot of the current level and rebuilds it to that state when respawning.
# Coding Standards
Camel case is to be used for variable names. E.g. foo, bar, fooBar, barFoo.

Variable names should be short or abbreviations of what it relates to. E.g. rigidbody > rb, current > cur, movement > move.

Variables should be listed with public first then private.

Commenting is done at the start of an if/function block, overviewing what it does and/or outputs. This is put either on or above the line of scope.

Curly brackets are on separate lines.

## Assets
# Filename standards
We mainly used either "NameOfThing" with caps and no spaces or "Name_Of_Thing" with underscores as our naming conventions.
# Infrastructure
## File storage

[Google Drive](https://drive.google.com/drive/folders/1Xel08qy_AaQ8Utk4CijwpB96ZH8vNLNv?usp=sharing)
![infrastructure](https://user-images.githubusercontent.com/62001153/196338889-df48b3da-5cf2-4076-9445-261fd56d0f49.png)
![image](https://user-images.githubusercontent.com/62001153/197432495-a07b61e5-1654-42e5-b1f4-bdb2894bde9c.png)
[GitHub](https://github.com/HenroyK/DreamEngine)
![git files](https://user-images.githubusercontent.com/62001153/196339471-b1a29848-bb4b-4452-9391-84b552e2e23f.png)
![image](https://user-images.githubusercontent.com/62001153/197432545-73ef617b-36ed-46ff-b2c6-c34c4793472f.png)
## Game engine
The game is created using Unity 2021.2.8 for PC. We have since updated to 2021.3.5f1.