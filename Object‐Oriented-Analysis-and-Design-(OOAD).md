## 1. Introduction

Object-Oriented Analysis and Design (OOAD) is an approach to understanding a problem and planning a software system using classes and objects.

**Object-oriented analysis** focuses on what the system needs to do.

**Object-oriented design** focuses on how the system should be structured and how its different parts work together.

I use my C# project, **Heltevagten**, as an example.

## 2. Requirements Analysis

Before designing a system, it is important to understand its requirements.

Heltevagten simulates an emergency dispatch system where superheroes are assigned to incidents.

Examples of its requirements include:

- Register heroes.
- Report incidents.
- Select a suitable hero for an incident.
- Resolve incidents.
- Track hero availability.
- Use different strategies to select heroes.

These requirements help identify which classes, methods, and relationships are needed.

## 3. Identifying Classes and Responsibilities

A class represents a concept in the system and groups related data and behavior.

### Hero

The `Hero` class represents a superhero. Its attributes include `name`, `energyLevel`, and `isAvailable`.

It also contains operations such as `UseSignatureMove()`, `UseEnergy()`, and `RestoreEnergy()`.

### Incident

The `Incident` class represents an incident. It stores information such as its description, location, severity, and resolution status.

### DispatchCenter

The `DispatchCenter` class coordinates heroes and incidents. It registers heroes, reports incidents, dispatches heroes, and resolves incidents.

Separating responsibilities makes the system easier to understand and maintain.

## 4. UML Class Diagram

UML stands for Unified Modeling Language. It is a visual language used to describe and design software systems.

My Heltevagten UML class diagram shows classes, attributes, methods, interfaces, dispatch strategies, and exceptions.

A class box is generally divided into three sections:

1. Class name.
2. Attributes or data.
3. Methods or operations.

The diagram helps me understand how the different parts of the application are organized.

*Figure 1: Heltevagten UML class diagram. Click the image to view it at full size.*

[![Heltevagten UML Class Diagram](https://github.com/user-attachments/assets/b8d7551c-f354-4cf0-85b1-c0ce7e284325)](https://github.com/user-attachments/assets/b8d7551c-f354-4cf0-85b1-c0ce7e284325)

## 5. Interfaces and Abstraction

An interface defines a contract that a class can implement.

In Heltevagten, `IDispatchStrategy` defines the `SelectHero` operation used to choose a hero for an incident.

The diagram also includes `IFlyable`, `ISuperStrong`, and `IHealable`, which represent different capabilities.

Interfaces help separate what an object can do from the details of how that behavior is implemented.

## 6. The Strategy Pattern

The Strategy Pattern allows different algorithms to be selected through a common interface.

Heltevagten includes three dispatch strategies:

- `FirstAvailableStrategy`
- `StrongestHeroStrategy`
- `HighSeverityStrategy`

Each strategy provides its own way of selecting a hero. The `DispatchCenter` uses the common `IDispatchStrategy` interface, allowing different selection rules to be used.

This design makes it easier to add or change a strategy without rewriting the entire dispatch system.

## 7. Relationships Between Classes

A class diagram helps show how the different parts of a system relate to each other.

In Heltevagten:

- `DispatchCenter` works with collections of heroes and incidents.
- The dispatch strategies use the `IDispatchStrategy` contract.
- The specialized hero classes represent different superhero types.
- The custom exceptions represent specific error situations.

These relationships help explain the structure of the application. The exact inheritance and interface implementation relationships can be verified in the C# class declarations.

## 8. Exceptions and Error Handling

The UML diagram includes two custom exceptions:

- `HeroUnavailableException`
- `NoSuitableHeroFoundException`

These represent situations where dispatching cannot proceed as expected.

Using specific exceptions makes it easier to distinguish different errors and handle them appropriately.

## 9. From Analysis to Design

Analysis identifies what the system must do. Design determines how the system will be structured to achieve those requirements.

For example:

- **Requirement:** The system must select a suitable hero for an incident.
- **Design:** Use `IDispatchStrategy` and separate strategy classes for different selection rules.
- **Implementation:** `DispatchCenter` uses the selected strategy when dispatching a hero.

## 10. Reflection

Working with OOAD has helped me understand why it is useful to plan a system before writing all the code.

The Heltevagten UML diagram helps me connect requirements with classes, interfaces, strategies, and exceptions.

I want to improve my ability to create UML diagrams, identify class responsibilities, and explain the difference between inheritance, interface implementation, and association.