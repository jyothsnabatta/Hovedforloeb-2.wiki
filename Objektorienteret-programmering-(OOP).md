## 1. Introduction

Object-Oriented Programming (OOP) is a way of organizing code using classes and objects.

I use my C# project **Heltevagten** as an example. The program simulates a system where superheroes are dispatched to handle different incidents.

## 2. Classes and Objects

A class is a blueprint that defines data and functionality. An object is a specific instance of a class.

In Heltevagten, objects are created from classes such as `HealingHero`, `StrongHero`, and `FlyingHero`.

Hero healingHero = new HealingHero("Healing Hero", 80);

Hero strongHero = new StrongHero("Strong Hero", 100);

Hero flyingHero = new FlyingHero("Flying Hero", 90);


The `new` keyword creates objects. The variables use the type `Hero`, while the objects are created from specific hero classes.

## 3. Encapsulation

Encapsulation means protecting an object's data and controlling how other parts of the program access it.

In C#, access modifiers such as `private` and `public` control access. In my program, `_heroes` is declared as `private static`, so the field cannot be accessed directly from outside the class where it is defined.

## 4. Inheritance

Inheritance allows specialized classes to be created from a common base class.

Heltevagten includes `HealingHero`, `StrongHero`, and `FlyingHero`. They represent different types of heroes. I need to review their class declarations to document the exact inheritance structure.

## 5. Interfaces

An interface defines a contract that a class can implement.

In Heltevagten, `IDispatchStrategy` represents different strategies for selecting a hero. The available strategies include `FirstAvailableStrategy`, `StrongestHeroStrategy`, and `HighSeverityStrategy`.

This makes it possible to change the dispatch strategy without rewriting the code that uses it.

## 6. Polymorphism

Polymorphism allows objects of different concrete types to be used through a common type or contract, while their behavior can differ.

In my program, heroes can be stored and handled using the common type `Hero`.


foreach (Hero hero in _heroes)
{
    Console.WriteLine($"Signature move: {hero.UseSignatureMove()}");
}


The program calls `UseSignatureMove()` on each hero. The exact behavior depends on how the method is implemented in the hero classes.

## 7. Generic Methods and Lambda Expressions

The program uses a generic search method with a lambda expression to find an incident that has not been resolved.


_dispatchCenter.FindFirst(
    _incidents,
    incident => !incident.IsResolved
);


The lambda expression `incident => !incident.IsResolved` defines the condition: the incident must not be resolved.

## 8. Reflection

Working on Heltevagten has helped me practise classes, objects, common types, strategies, and lambda expressions.

I would like to improve my understanding of the difference between inheritance and polymorphism. I also want to learn more about how interfaces make it easier to replace one strategy with another without changing the code that uses it.

## 9. UML Class Diagram

The UML class diagram shows the structure of my Heltevagten project. It gives an overview of the main classes, interfaces, methods, attributes, and dispatch strategies.

The diagram includes:

- **Hero:** Represents a superhero and its properties and actions.
- **Incident:** Stores information about an incident, including its severity and resolution status.
- **DispatchCenter:** Manages heroes, incidents, and the dispatch strategy.
- **Specialized heroes:** `FlyingHero`, `StrongHero`, and `HealingHero`.
- **Interfaces:** `IDispatchStrategy`, `IFlyable`, `ISuperStrong`, and `IHealable`.
- **Dispatch strategies:** `FirstAvailableStrategy`, `StrongestHeroStrategy`, and `HighSeverityStrategy`.
- **Custom exceptions:** `HeroUnavailableException` and `NoSuitableHeroFoundException`.

The diagram helps me understand how the different parts of the application are organized and how the design supports different hero abilities and dispatch strategies.

**Reflection:** Creating and reviewing a UML class diagram helps me connect the theory of OOP with the structure of my actual C# project.

[![Heltevagten UML Class Diagram](https://github.com/user-attachments/assets/b8d7551c-f354-4cf0-85b1-c0ce7e284325)](https://github.com/user-attachments/assets/b8d7551c-f354-4cf0-85b1-c0ce7e284325)

*Figure 1: Heltevagten UML class diagram. Click the image to view it at full size.*
![Heltevagten](https://github.com/user-attachments/...)


