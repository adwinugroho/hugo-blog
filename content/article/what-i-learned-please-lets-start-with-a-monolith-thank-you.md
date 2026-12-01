---
title: "Please Let's Start with a Monolith. Thank You"
date: 2026-11-10T09:12:52+07:00
draft: false

categories: ["TIL", "WIL", "Incident", "Research"]
tags: ["architecture", "system design", "engineering", "microservices", "monolith", "distributed system"]
toc: false
author: "adwin"
---

I still remember when I was young, how interesting Pascal was to me. How easy it was to build software with Visual Basic 6.0. Just open it, then drag and drop the components we need. If I wanted to build a library management system, we would just put everything in one programming language, one database, and, of course, one server node. Although I only discovered what good software engineering looked like when I was in high school, I learned about concepts like `Object-Oriented Programming`, `Design Patterns`, and `Model-View-Controller` in the PHP CodeIgniter framework. It was so easy to maintain and very reliable.

Over the years, when I went to college, I learned about `computer science`: how computers, programs, and even electricity really work. Despite choosing the `Data Science` field for my undergraduate research, I still had to make a difficult choice after graduation. I wasn't confident in my math skills, so I applied for backend engineering jobs. I thought the real world of software engineering would not be too different from what I experienced at university, but I was wrong. The real world of software engineering is very different. Many companies, especially tech startups, use microservices architecture.

### Introduction

1. Monolith

What is a monolith? It's an architecture where the entire application, including the user interface, business logic, and data access layer, is packaged and deployed as a single unit. One repository, one place. A monolithic program holds all the classes, functions, and namespaces for the entire application [^1]. The whole application is developed and deployed as a single project, even when the project involves multiple developers.

In most cases, people start by deploying a monolithic application on a single server. However, this doesn't mean a monolith is limited to one server or one instance. You can still run multiple instances of the same application behind a load balancer to handle more traffic. The key characteristic of a monolith is that the application is deployed as one unit, not necessarily that it runs on only one server.

2. Microservice

Then what is a microservice? By definition, microservices are independently releasable services that are modeled around a business domain [^2]. A service encapsulates functionality and makes it accessible to other services via networks-you construct a more complex system from these building blocks. One microservice might represent inventory, another order management, and yet another shipping, even cart service, but together they might constitute an entire e-commerce system. Microservices are an architectural choice that focuses on giving you many options for solving the problems you might face [^2].

Unlike a monolith, each microservice can be developed, deployed, and scaled independently. Each service owns a specific business capability and communicates with other services through well-defined interfaces. Even better, you can choose whichever programming language you want for each specific service.

Sounds great, right? Well, not so fast. There is a price to pay for all those benefits, and we will get to that later.

### Why?

1. Why and when should we consider monolith as an architecture?

In most cases, a monolith is the ==simplest way to develop an application==. We don't have to overthink communication between services or which programming language we should use. In many cases, a monolith is cheaper than microservices. I think that's the major reason why I would go with a monolith.

If I need to know a user's ID for a booking, I can just use a JOIN query (relational database). I don't need to make an HTTP request to another service just to retrieve that information. Everything is already within the same application.

Always remember the famous quote:

> Communication is the key.

The strengths of a monolith include simpler communication, debugging, testing, deployment, and development [^3]. WHAT? THAT'S the main purpose of building an application, isn't it? Exactly!!!!!

And please, don't misunderstand me. A monolith doesn't mean you have to put everything into one giant file or mix all your business logic together. You can still separate your application into modules based on business domains. For example, you can have separate modules for users, bookings, payments, and inventory.

This approach is often called a Modular Monolith. You get separation of concerns and clear boundaries between modules without introducing the complexity of distributed communication [^1].

You can also scale a monolith horizontally by running multiple instances behind a load balancer. So, if your application starts receiving more traffic, you don't necessarily have to migrate to microservices immediately.

Start simple, but keep your code organized. That's the point!

2. Why and when should we consider microservices as an architecture?

It's a SUPER APP! It's popular right now in the TWENTY-TWENTIES. Hello? Building an application with monolithic architecture? So lame, bro! Are you a boomer? Do you know about distributed systems? A little thing called the `Cloud Native Computing Foundation`? Have you heard that `MAANG` companies use microservices? Please, bro, be serious!

Since microservices are independent, can you guess? They're easier to scale independently and can provide better flexibility for high availability, releasing new features, or just migrating a service. Imagine an e-commerce event during double-date sales, booking a concert ticket when thousands of people are trying to get one, or simply ordering food from a ride-hailing app.

These are situations where different parts of an application might experience different levels of traffic. For example, the order service might receive a massive number of requests while the user profile service receives relatively fewer requests. With microservices, you can scale the order service independently without having to scale the entire application.

But here is the thing: having a huge number of users is not the only reason to choose microservices.

There are other reasons, such as independent deployment, team autonomy, different business domains, and the need to scale specific services independently. When multiple teams work on different business capabilities, microservices can help them develop and release their services without always depending on other teams. However, remember what I said earlier?

> Communication is the key.

This is where things get interesting. And by interesting, I mean painful. LMAOOOO!

In a monolith, communication between components usually happens through function or method calls within the same process. It's relatively straightforward. You call a function, pass some parameters, get the result, and continue your business logic. But with microservices? Welcome to distributed systems!

You have to deal with network communication. HTTP requests, gRPC, message brokers, event-driven architecture, and many other things. You need to think about network latency, timeouts, retries, circuit breakers, service discovery, and distributed tracing. What happens when Service A successfully processes a request, but Service B fails? What if a message is delivered twice? What if a service is temporarily unavailable? How do you maintain data consistency across multiple services?

These are not just theoretical problems. They're real engineering challenges that you need to handle in production And the complexity doesn't stop there. You also need proper monitoring, logging, deployment pipelines, infrastructure, and operational practices to keep everything running smoothly. Microservices give you flexibility, but they also introduce operational and architectural complexity. You are not just building an application anymore. You're managing a distributed system.

So, please, don't choose microservices just because they are popular or because big tech companies use them.

### Conclusion

For me, whatever you build, at the earliest stage, please start with a monolithic architecture.

The clearest differences between monoliths and microservices are how components communicate, how they are deployed, and how independently they can be scaled. The number of users and incoming requests can also influence your architectural decisions, but they're not the only factors. So why should you use microservices when you know the application you're building is just starting out? Maybe the number of users is still very small, the business requirements are not that complicated, or it's just an internal application.

You might think you should start with microservices when you are just learning or building a portfolio for a new job application. And that's totally fine! Learning distributed systems is important, especially if you want to become a better backend engineer. But when you're building a real product, please think about the actual problems you are trying to solve. Don't introduce distributed-system complexity when you don't need it yet.

You can always start with a well-structured monolith, keep your modules separated, and evolve your architecture when the business and technical requirements demand it. Microservices are not the next level of monolith. They are a different architectural choice with different trade-offs.

So, please, start with a monolith. Thank you!

### References

[^1]: MICROSERVICES VS. MONOLITHIC ARCHITECTURES THE DIFFERENTIAL STRUCTURE BETWEEN TWO ARCHITECTURES. Nada Salaheddin ELGHERIANI, Nuredin Ali Salem AHMED. MINAR, International Journal of Applied Sciences and Technology 2022.

[^2]: Building Microservices: Designing Fine-Grained Systems (Second Edition). Sam Newman, O'Reilly.

[^3]: MICROSERVICES ARCHITECTURE: A BETTER OPTION OVER MONOLITHIC ARCHITECTURE. Lawal Moshood O., Ileladewa Adeoye A., Lawal Habibu O., Lawal Balkis A. International Conference of Sciences, Engineering & Environmental Technology (ICONSEET), 5(19): 148–156, 2020.
