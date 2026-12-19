# CS 230 Project three final

This repository contains my completed software design document, `CS 230 Project three final.docx`.

## Summary of the Client and Requirements

The client was The Gaming Room, a company that already has its game available, called "Draw It or Lose It" as an Android app. They wanted to bring the game to other platforms so players could compete together from desktop and mobile browsers. As a worker at Creative Technology Solutions (CTS), I designed a web-based version. The design had to support teams with multiple players each, unique names for games, teams, and players, and a match of four 60-second rounds. Stock drawings are revealed at a steady rate and finish at 30 seconds. If the active team runs out of time, the other teams each get one guess in a 15-second window.

## What I Did

I explained technical decisions in plain language that a client and a development team could both follow. The Design Constraints section covers timing, fairness, and shared state. For example, it says the server must decide whether a guess arrived in time, because browsers only display the countdown. The Recommendations section follows through on this with a specific set of steps. A Linux server, a Java backend, a relational database, and secure WebSockets. I also described what happens when a client disconnects, a game server fails, or the database goes down.

## How the Design Document Helped with Coding

Working out the domain model before coding made the Java code easier to write. I knew Game, Team, and Player would inherit from an Entity base class that holds an ID and a name. I knew GameService would be a singleton, so every caller sees the same registry. Writing the rules for unique names and IDs first meant I could code and test them against a pre-set design. It also showed me the limits of the prototype. The in-memory singleton resets on restart and works for only one Java process, so a real deployment needs a database that enforces uniqueness.

## What I Would change

I would change the System Architecture View. It still holds the template's placeholder note. I would replace it with a diagram showing the browser clients, load balancer, Java game servers, database, and image storage with a CDN, and the connections between them. That would help readers see in one picture how the platform choices, storage, and network fit together.

## Interpreting what users Need

The client wanted players on different devices to compete fairly, so I treated fairness, speed, and security as core needs. That led to server-controlled deadlines, reconnect snapshots, and sending only the clue segments a player is allowed to see. It also led to small image segments tested on slow connections, so the 30-second reveal is not delayed. Considering the user's needs matters because a design that ignores them can be technically sound and still unusable. Players will not keep using a game that lags, lets people cheat, or exposes their information.

## My Approach to Designing Software

I started with the requirements, then modeled the objects and their relationships, and then evaluated platforms against the client's needs. In the future, I would use the same steps and add a few more techniques. I would draw UML and architecture diagrams early. I would list failure cases, such as outages and slow networks, before choosing technologies. I would test a small prototype before committing to a full design. I would also ask the client questions early, such as expected traffic, because the answers affect hosting and storage decisions.
