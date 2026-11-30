---
title: "Please Let's Start With a Monolith. Thank You"
date: 2026-11-10T09:12:52+07:00
draft: true

categories: ["TIL", "WIL", "Incident", "Research"]
tags: ["architecture", "system design", "engineering", "microservices", "monolith", "distributed system"]
toc: false
author: "adwin"
---

I still remember, when I was young, I just know how interesting Pascal is. How easy to make a software with Visual Basic 6.0. Just open, then drag and drop the component we need. If I want to build a management library, we just put all on one language programming, one database, and of course one server node. Altought I just found out how a good software is when I was on highschool, how the concept `Object Oriented Programming`, `Design Pattern`, what is `Model View Controller` on PHP Codeigniter framework very easy to maintain and very realiable.

Over the years, when I go to collage, I learn about `computer science` how computer, program, and even electricity really works. Despite I choice `Data Science` field on my undergraduate research I still must make a hard choice when I graduated. I not confident on my math skill so, I applied a backend engineering jobs. I thought the world of a real software engineer not too far between I was on my university, but, I am wrong. The real world of software engineer have many difference, most of company especially startup use a microservice architecture.

### Introduction
1. Monolith
What is monolith? Where all of entire application is. Including user interface, business logic, and data access layer is packaged, and deployed as a single unit. One repository, one place. Monolithic program holds all classes, functions, and namespaces for the entire application [^1]. The whole application developed and deployed on single project, even, the project need a multiple developers.

2. Microservice
Then what is microservice? By the definition microservices	are	independently	releasable	services that	are	modeled	around a business	domain.	A	service	encapsulates	functionality	and	makes	it	accessible	to other	services	via	networks—you construct	a	more	complex	system	from	these building	blocks.	One	microservice	might	represent	inventory,	another	order management,	and	yet	another	shipping,	but	together	they	might	constitute	an entire	ecommerce	system.	Microservices	are	an	architecture	choice	that	is focused	on	giving	you	many	options	for	solving	the	problems	you	might	face [^2].

### Why?
1. Why and when we should consider monolith as architecture?
In most cases, monolith applications are installed on single system, monolithic is ==simplest way to develop application==. We not overthinking about communication between service or should use what programming language, a lot monolithic is cheaper than microservices. I think that the major reason why I should go on monolith. If I need who is user ID booking, is just use join query (relational database). Always remember the famous quotes among the world.

> Communication is the key.

The strength of monolith is overlapping concerns, debug and testing, deployment, and development [^3]. WHAT? THAT'S the main purpose of building application is not it? Exactly!!!!!


2. Why and when we should consider microservices as architecture?
It's a SUPER APP! It's a popular right now on TWO THOUSAND AND TWENTYs. Hello? Building application with monolith architecture? So lame bro! Are you boomer? Do know about distributed system? A little thing called `Cloud Native Computing Foundation`? Did you hear `MAANG` use microservices? Please bro be serious! Since microservices is very indipendently you can guess? Is easier to scaling, release a new feature, or just migrate a service. At the moment you realize the e-commerce event on twin date, the moment you realize how very slow booking a concert ticket, or just ordering food from ride hailing app. You just need a microservice architecture. ==When the requests, users is very very huge==.

### Conclusion
For me, whatever you build, at the first at the stage, please start with a monolithic architecture. Very clear point between monolith and microservices is communication and the number of users. So why you should use microservices since you know the application you build is just start at the stage or maybe the users is so small amount because it's a internal application. You might think should start with microservices when you just learn or the portofolio for applying a new job it but if not, please, start with monolith thank you.

### References
[^1] MICROSERVICES VS. MONOLITHIC ARCHITECTURES THE DIFFERENTIAL STRUCTURE BETWEEN TWO ARCHITECTURES. Nada Salaheddin ELGHERIANI, Nuredin Ali Salem AHMED. MINAR, International Journal of Applied Sciences and Technology 2022.

[^2] Building Microservices Designing Fine-Grained Systems (Second Edition) Sam Newman, O'Reily.
