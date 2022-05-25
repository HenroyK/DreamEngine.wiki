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
Factory for objects ("timeline")
# Coding Standards
Camel case is to be used for variable names. E.g. foo, bar, fooBar, barFoo

Variable names should be short or abbreviations of what it relates to. E.g. rigidbody > rb, current > cur, movement > move

Variables should be listed with public first then private.

Commenting is done at the start of an if/function block, overviewing what it does and/or outputs. This is put either on or above the line of scope.

Curly brackets are on separate lines.

## Assets
# Filename standards

# Infrastructure
## Game engine
The game is created using Unity 2021.2.8 for PC.
## Audio
### Unity inbuilt audio