---
slug: by-jg-story-behind-a-signature
title: "By JG: The Story Behind a Signature"
authors: [byjg]
date: 2026-12-27
tags: [history, opensource, linux, delphi, xmlnuke, gluo]
description: "From a CP 200 to the PHP components: where the name ByJG comes from, and how the programs I have written since 1992 relate to what ByJG does today."
image: ./cover.png
---

# By JG: The Story Behind a Signature

![Old ByJG programs from 1997 (JGInstall, Equation Draw and BuscaFoto) next to the 2026 projects: Gluo, DockNimbus, EasyHAProxy, n8n-gitops, Parolsh and ByJG Docs MCP](./cover.png)

Since I was a child I liked to play with the initials of my name, the J and the G. I also liked to make many things, and I used to say that everything I made was "designed by JG".

When I was 9 I got my first computer, a CP 200, a Brazilian version of the Sinclair ZX81, with a Z80 processor. I started to study things that I did not even know how they worked, and the signature went along into the programs.

{/* truncate */}

## A study card in 16 KB

The first program I wrote on the CP 200 took a few years to finish. I am serious. It simulated a study card, one of those paper cards, with the title and the summary.

The memory was 16 KB, and that was not enough for much. The worst part was having nowhere to save: each time I started, I had to write the program again from scratch. That only ended when I got a National tape recorder and could keep my programs on cassette tapes.

The study card program was never really used. But simple things, like making a sign scroll from one side of the screen to the other, were challenges to beat, and I wrote down what I learned in a notebook called "Dica Boa" ("Good Tip" in Portuguese).

The 16 KB also taught me to pay attention to the limits of the machine, and that is something I have always taken care of since then.

Later I had a short time with an Exato Pro, made by CCE and based on the Apple II, and that is where I got to know Assembly language in more depth. On the IBM XT I started with DOS, and then came Windows.

## From "by JG" to ByJG

The CP 200 programs no longer exist, but the way that knowledge was shaped back then continues, and it kept evolving.

Some time ago I went looking for the old ByJG site on an external drive, where I keep the copy of several computers, and I also found the source code of programs I have written since 1992. The signature was in almost all of them.

In the Clipper utilities from 1993 the comments already ended with "by J.G.". The Visual Basic programs had a "Design By JG" on the screen, and in CatDisco, which cataloged the files on floppy disks, you could click on it.

In one of my libraries I even found an animation. While the program waited for a key, the letters kept changing in the corner of the screen:

```text
STATIC VetAnima := {"   jg","   Jg","   JG","   jG",;
  "b  jg","b  Jg","b  JG","b  jG","by jg","by Jg","by JG","by jG",;
  "By jg","BY Jg","bY JG","by jG","by jg","   Jg","   JG","   jG"}
```

In 1995 the default header of my reports was "BYJG DESENVOLVIMENTO DE SISTEMAS E CONSULTORIA" (systems development and consulting). The "by" and the "JG" were already together, as a single name.

## The common code

Another thing repeats in these programs. I always tried to put the common code in places where it could be reused.

In Clipper, between 1993 and 1996, I wrote systems for schools, payroll and store control. The place for the common code was CLIPLIB, my personal library, with the menus, the generic data entry screens, the printing and the passwords. In Visual Basic it was a folder called `PUB`, with the modules that the programs shared.

## The Delphi programs

In 1997 I was already writing in Delphi, and the programs from that time went to the ByJG site:

- **JGInstall**: created the installer for other programs, on floppy disks or in a single executable.
- **BuscaFoto**: browsed a site and downloaded its images, with a queue and up to 10 simultaneous downloads.
- **Equation Draw**: drew the graph of a mathematical function.
- **Tags e Tips**: showed a funny phrase when Windows started.
- **Catalogador de Discos**: the continuation of CatDisco.

JGInstall was the biggest of them. The oldest copy I have is version 1.2, from July 1997, and the last one is 5.03, from 2003. In 1998 it gained a protection option: the protected installer only worked with a key released over the internet. The key was calculated by a CGI, also written in Delphi, on the ByJG site.

## Linux

It was at Unitech that I was introduced to Linux. I saw that things were much simpler than they looked with the Windows layer, where everything had to be installed, registered and paid for.

I knew that world well, because JGInstall did exactly that: it installed, registered and asked for a key.

## From the framework to the components

At Unitech I also created a standard for the ASP pages, where the includes held the common code. I told that part in [A Complete Ecosystem](/blog/byjg-engineering-ecosystem).

Then came the idea of the framework. Instead of a library that the program calls, XMLNuke was the whole structure, and I only wrote what each page did. It was my first open source project, and it even went through university with me: my final project at UCSal, in 2003, was XMLNukeDB, a database of XML documents that later became its storage layer.

Over time I realized that a huge and rigid framework was not very good. To use a small part of XMLNuke you had to install all of it. So I decided to break XMLNuke into smaller components that can be used separately.

In a way I went back to the idea of CLIPLIB. The difference is that now each part has its own repository, its own tests and its own version.

## What made it to today

With the old code in hand, I went to check what is still alive.

The clearest case is [AnyDataset](/docs/php/anydataset). The classes `AnyDataset`, `AnyIterator` and `IteratorFilter` are in the 2005 copy of the ByJG site, inside XMLNuke. In 2015 they moved to a separate project, and the message of the first commit is "Started the migration from XMLNuke". [Cache Engine](/docs/php/cache-engine), [XmlUtil](/docs/php/xmlutil) and [ImageUtil](/docs/php/imageutil) also came from there.

The Brazilian postal code (CEP) lookup, which started in 2006, is still online, rewritten with [Gluo](/docs/php/gluo). Gluo is a framework again, but made with what I learned. It joins the components, and each one still works without it.

No code from JGInstall remains, but the problem it solved is still with me. In 1997 it was installing a program from floppy disks. Today it is preparing a machine with [shellscript.download](https://shellscript.download) or turning servers into a platform with [DockNimbus](/docs/devops/nimbus).

BuscaFoto, Equation Draw and Tags e Tips ended there.

## The work that stayed in the companies

So far I have talked about the products, the ones that were maintained and the ones that evolved. But a good part of what I did does not have a repository with my name on it. It is the modernization, transformation and DevOps work that stayed in the companies I worked with:

- **ECOS**: in the 90s, I migrated data from the mainframe to be processed in Clipper.
- **SOMAR**: at Unitech, I led the move of the school enrolment system, which was written in VB6, to the web in ASP. It was something totally innovative at the time.
- **Power Inc.**: a startup that put Orkut, MySpace, Hi5 and LinkedIn together in a single login. I was a founding engineer and I created PowerScript there, a language in XML to automate the access to each network.
- **Peixe Urbano**: one of the startups that made history in Brazil. I rebuilt the payments part, and that helped the company to expand to Mexico, Argentina and Chile.
- **MaxMilhas**: another one that made history. I was the CTO and we rebuilt the search and pricing engine. It was in those days that I extracted the first components from XMLNuke.
- **Audima**: I was a founding engineer. I built the platform that turned the text of a website into audio. [YAJ](/docs/js/yaj) was born there, to avoid conflicts with the jQuery of the customers' websites.
- **SkipTheDishes**: already in Canada, I worked in the Core Services team, which took care of the infrastructure shared by the whole company. One of the things I did was to automate the RabbitMQ cluster with Terraform. I also rebuilt the CI/CD of the company without stopping the work of the teams.
- **Rivalry**: I moved services that were running on virtual machines to Kubernetes, and took care of the monitoring and the automation of the infrastructure.
- **KingPanda**: I created the platform from scratch, using [RestServer](/docs/php/restserver) and the other components.

One side always fed the other. The problems of the companies became components, and the components went back to solve the problems of the next company.

## The timeline

| Period | What I was writing | Where the common code lived |
|---|---|---|
| Childhood | The first programs, on the CP 200 and the Exato Pro | The "Dica Boa" notebook |
| 1992 to 1996 | Systems in dBase, Clipper and Visual Basic | CLIPLIB and the `PUB` folder |
| 1997 to 2003 | JGInstall, BuscaFoto and other Delphi programs | Delphi components |
| 2000 to 2003 | Web systems in ASP | Includes |
| 2002 to 2014 | Sites and services, such as SMS and CEP | XMLNuke, everything in one place |
| 2015 to 2024 | PHP APIs and Docker tools | Independent PHP components |
| 2025 and 2026 | Gluo, DockNimbus, n8n-gitops, Parolsh and ByJG Docs MCP | The same components, joined by Gluo |

Today ByJG maintains more than 50 open source projects and offers consulting in platform architecture, Kubernetes and DevOps.

The name is still the signature I put on things when I was a child, but, like any name, it carries with it what I learned and how it evolved.
