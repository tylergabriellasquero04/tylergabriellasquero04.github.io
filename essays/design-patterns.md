---
layout: essay
type: essay
title: "Why Reinvent the Wheel? Understanding Software Design Patterns"
# All dates must be YYYY-MM-DD format!
date: 2026-12-10
published: true
labels:
  - Software Engineering
  - Design Patterns
  - Manoa Forums
---
<img class="img-fluid" src="../img/design-patterns.jpg" alt="Architectural house blueprint" width="600">
*Image source: [ElasticComputeFarm on Pixabay](https://pixabay.com/photos/floor-plan-blueprint-house-home-1474454/).*


## A Blueprint for Better Software

Imagine trying to build a house without a blueprint. Although it may be possible, the process would likely involve a lot of trial and error, unnecessary work, and unexpected problems. Instead, builders can rely on existing designs and techniques that have been proven to work. A similar approach can be taken in software development through the use of design patterns.

Design patterns are reusable solutions to common problems that developers may encounter when designing software. Rather than providing an exact piece of code to copy, they provide a general approach that developers can adapt to fit the needs of their projects.

There are three main categories of design patterns: creational, structural, and behavioral. These categories focus on how objects are created, how components are organized, and how components interact with one another, respectively. While looking back at the code for my software engineering final project, Manoa Forums, I noticed examples of all three categories.

## One Client, Many Responsibilities

Manoa Forums is a web application that provides students at the University of Hawaiʻi at Mānoa with a platform to communicate and participate in discussions. Since our application handles user accounts, posts, and comments, having consistent access to our database is important.

One example of a creational design pattern found in our project is a Singleton-style approach. In our `prisma.ts` file, we create and export a shared Prisma client:

```typescript
const adapter = new PrismaPg({ connectionString });
const prisma = new PrismaClient({ adapter });

export { prisma };
```

Instead of creating a new Prisma client every time we need to access our database, different parts of our application can import and reuse the same client. Although our implementation does not strictly guarantee a single instance across every execution environment, it follows the general idea behind the Singleton Pattern while making our code easier to maintain.

## Connecting the Pieces

The Adapter Pattern can be compared to using a travel adapter to charge an electronic device in another country. It allows two different interfaces to work together without having to replace either component.

In Manoa Forums, our group uses the `PrismaPg` adapter to allow Prisma to communicate with our PostgreSQL database. By using an existing adapter, we were able to connect these technologies without having to develop the underlying database communication ourselves.

This example helped me understand how design patterns can simplify the development process by allowing developers to take advantage of existing solutions.

## A Strategy for Authentication

One of my main contributions to Manoa Forums was developing the account authentication features. Our application uses NextAuth to allow users to sign in using their email or username and password.

NextAuth's provider architecture follows the general concept behind the Strategy Pattern, which allows different approaches to performing a task to be organized behind a common interface.

Although our project currently uses the Credentials provider, NextAuth also supports providers such as Google and GitHub. If our group wanted to introduce additional sign-in methods, we could do so without completely redesigning our authentication system. This demonstrates how design patterns can make software more flexible and easier to expand.

## Recognizing Patterns Beyond the Classroom

Throughout this semester, I primarily focused on making sure that my code worked and accomplished its intended purpose. However, learning about design patterns helped me recognize that how we design and organize our code is also important.

Something I found interesting was that our group was already utilizing design patterns without necessarily realizing it. Many of the frameworks and libraries we used throughout the semester already incorporated these concepts.

Moving forward, I believe that having a better understanding of design patterns will help me become a better software developer and make better decisions when working on future projects. Although every software project may have different requirements, developers do not always need to come up with entirely new solutions to the problems they encounter.

Sometimes, rather than reinventing the wheel, the better approach is to understand how the wheel works and determine how it can be adapted to fit our needs.

## AI Usage

ChatGPT was used to assist with identifying design patterns in our project's source code, organizing the essay, drafting, and revising its content. Grammarly was used for spell-checking, punctuation, and grammar.

