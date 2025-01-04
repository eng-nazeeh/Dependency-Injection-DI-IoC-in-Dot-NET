# Dependency Injection (DI / IoC) in .NET

> A practical .NET learning repository that covers the essential fundamentals of Dependency Injection every developer should understand and apply in real-world applications.

---

## Overview

This repository contains the core concepts of **Dependency Injection in .NET**, starting from tightly coupled code and moving toward clean architecture, abstraction, inversion of control, service registration patterns, and service lifetime management.

It is designed as a **step-by-step educational path** where each project focuses on one important concept, explains its purpose, and highlights the problem it solves in professional software development.

---

## Why This Repository Matters

Dependency Injection is one of the most important design practices in modern .NET development because it helps developers build applications that are:

- Easier to maintain
- Easier to test
- More flexible
- More scalable
- Less tightly coupled

This repository is intended to help learners understand not only **how to use DI**, but also **why it is necessary**.

---

## How to Use This Repository

This repository is organized as a step-by-step learning path.  
Each project focuses on one Dependency Injection concept in .NET.

To get the most value from this repository:

1. Start with `M01.DependencyHell` to understand the problem.
2. Continue in order until `M12.ServiceLifeTime`.
3. Run each project independently and compare the implementation style.
4. Focus on the design problem each module solves, not only the syntax.

Each project is intentionally small and focused to make the concept easier to understand and apply in real-world .NET applications.

---
## Prerequisites

To explore the projects in this repository, you should have:

- Basic knowledge of C#
- Basic understanding of object-oriented programming
- .NET SDK installed
- Visual Studio or Visual Studio Code
---
## Notes

The projects in this repository are arranged in a progressive order.  
It is recommended to study them sequentially, because each module builds on concepts introduced in the previous one.
---

# Training Modules

## 01 — M01.DependencyHell

**Main Idea**  
This project introduces the problem of **dependency hell**, where classes create and manage their dependencies directly.

**Why We Use This Concept**  
Understanding the problem comes first before understanding the solution. This module shows why unmanaged dependencies make code difficult to evolve.

**Problem It Solves**  
It highlights the dangers of tightly coupled code, poor maintainability, fragile design, and difficult unit testing.

---

## 02 — M02.DependencyInversionPrinciple

**Main Idea**  
This project explains the **Dependency Inversion Principle (DIP)**, one of the SOLID design principles.

**Why We Use This Concept**  
We use DIP to ensure that high-level modules depend on abstractions rather than concrete implementations.

**Problem It Solves**  
It solves rigid architecture issues where business logic becomes directly tied to low-level implementation details.

---

## 03 — M03.InversionOfControlPrinciple

**Main Idea**  
This project focuses on the **Inversion of Control (IoC)** principle.

**Why We Use This Concept**  
IoC shifts responsibility for dependency management away from the class itself and into an external mechanism.

**Problem It Solves**  
It solves the problem of classes having too much responsibility and being difficult to reuse, replace, or manage.

---

## 04 — M04.ConstructorInjection

**Main Idea**  
This project demonstrates **constructor injection**, the most common and recommended form of Dependency Injection in .NET.

**Why We Use This Concept**  
Constructor injection makes dependencies explicit and ensures that objects are created in a valid and complete state.

**Problem It Solves**  
It solves hidden dependency problems and improves clarity, immutability, and testability.

---

## 05 — M05.CoreTemplatedServices

**Main Idea**  
This project covers the use of **core templated (generic) services**.

**Why We Use This Concept**  
Generic services allow the creation of reusable logic that works with multiple types while preserving a clean abstraction.

**Problem It Solves**  
It reduces duplication and solves the issue of repeating similar service implementations across different business cases.

---

## 06 — M06.GroupingServices

**Main Idea**  
This project shows how to **group related service registrations** in a structured way.

**Why We Use This Concept**  
As applications grow, organizing services becomes essential for readability and maintainability.

**Problem It Solves**  
It solves the problem of scattered, messy, and hard-to-maintain registration code.

---

## 07 — M07.ExtensionsVsDescriptors

**Main Idea**  
This project compares **extension methods** and **service descriptors** in the DI container.

**Why We Use This Concept**  
It helps developers understand different registration approaches and when each one is more suitable.

**Problem It Solves**  
It solves confusion around inconsistent service registration styles and improves registration design decisions.

---

## 08 — M08.MutlipleRegistrations

**Main Idea**  
This project explains scenarios with **multiple registrations** for the same service type.

**Why We Use This Concept**  
Some systems require multiple implementations of the same abstraction to support extensibility or strategy-based behavior.

**Problem It Solves**  
It solves the challenge of working with one contract that must be fulfilled by more than one implementation.

---

## 09 — M09.KeyedServices

**Main Idea**  
This project introduces **keyed services**, where multiple implementations are resolved using a key.

**Why We Use This Concept**  
Keyed services are useful when the application must select a specific implementation depending on context or runtime conditions.

**Problem It Solves**  
It solves ambiguity when several implementations exist and one precise service must be selected.

---

## 10 — M10.FactoryInstantiation

**Main Idea**  
This project demonstrates **factory-based instantiation**.

**Why We Use This Concept**  
Factories are used when object creation requires custom logic, conditions, or runtime values beyond standard container registration.

**Problem It Solves**  
It solves complex instantiation scenarios that are not suitable for direct registration alone.

---

## 11 — M11.ResolveServiceOnStartup

**Main Idea**  
This project explains how to **resolve services during application startup**.

**Why We Use This Concept**  
Some services need to run early for initialization, validation, resource warm-up, or startup preparation.

**Problem It Solves**  
It solves deferred initialization issues where critical setup must be completed before the application starts serving requests.

---

## 12 — M12.ServiceLifeTime

**Main Idea**  
This project covers **service lifetimes** in .NET Dependency Injection:
- Transient
- Scoped
- Singleton

**Why We Use This Concept**  
Choosing the correct lifetime is essential for correct behavior, performance, and memory usage.

**Problem It Solves**  
It solves issues such as incorrect instance reuse, shared state bugs, and unintended memory retention.

---

## Learning Outcome

By completing these twelve projects, the learner will develop a strong practical understanding of:

- Why Dependency Injection is needed
- How DIP and IoC improve software design
- How services are registered and resolved in .NET
- How to choose the right injection pattern
- How to organize service registration effectively
- How to handle multiple implementations safely
- How to manage service lifetimes correctly

---

## Conclusion

This repository provides a solid foundation for building **cleaner, more modular, more testable, and more maintainable .NET applications** using Dependency Injection properly.

It is intended to serve as both a **learning resource** and a **practical reference** for developers who want to master DI and IoC in .NET.

---# Dependency Injection (DI - IOC)
