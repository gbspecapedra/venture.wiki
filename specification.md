# Scope

The project consists in the development of a complete web application with server and client modules.

# Introduction

## Context

The search for innovation is a permanent challenge for companies that want to gain a good place in the market. In this sense, finding ways to promote discussion and the development of innovative solutions is one of the main activities that contribute to this objective. This is where Hackathons events comes in.

Hackathons events are successful in companies from different sectors, including in the current company I am part of, with the aim of exercising creativity, stimulating brainstorming, creating new projects and training employees. In one of these events, an online tabletop RPG game was developed, however it was not completely finished, lacking to create the web interface for the management of players.

Thus, the proposal for this project is the development of the web application with player management, completing the online tabletop RPG game project developed previously.

The purpose of the web application is to provide online table RPG players with a unique dashboard showing all the games created and all in which they are participating. In addition to providing a public player profile and game guides.

## Audience

Men and women, from 16 to 34 years old, without training requirements, who enjoy electronic games (computers and/or cell phones), considered casual players. The one who plays unpretentiously, that is, plays just for fun, without worries and complex pretensions. Someone who doesn't have to worry about whether the game has been reset, trophies won, or won. Preference for relaxing and enjoying, regardless of whether or not you have progressed in the game.

## Requirements

### Functional Requirements (RF)

### Non-functional Requirements (RNF)

### Business Rules (RN)

### Limitations and Restrictions (LR)

# Modeling

## Use case diagram

The use case diagram provides a global view of the use cases and the actors that participate in them.

## Actors

## Detailing of use cases

In this section, each use case should be detailed. This breakdown should include a description of the use case, the list of actors participating in the use case, pre- and post-conditions, and event flows (basic, alternative, exception, sub-flows, etc.).

## Interface project

You can view the project layout in the [web](https://www.figma.com/file/n0HOpITD6ktjuBjSr5R8Eb/Venture?node-id=0%3A1) version. You must have a Figma account to access it.

## Classes diagram

Present the web application class diagram, briefly describing the classes and the relationships between them.

# Project

## Software Architecture

The application will adopt the use of the Single Page Applications (SPA) model. One of the biggest advantages of this model is that the rendering is on the client side and removes load from the server that has a lot to do and little slack and tries to save on it by passing heavy work to the client that always has a lot of slack, helping even to reduce chances of attacks being successful. There is traffic reduction to the server and this is obviously very good, especially parts that are always the same just don't travel anymore.

Furthermore, the SPA is extremely good for responsive sites and even offers a better user experience as the user won't have to see the page completely reloading over and over again.

Although SPA has its drawbacks, there are many reasons to want to use it. No wonder it is the most used front-end application model today. And the cool thing is that since it's JavaScript, the community behind it is huge.

## Information Architecture

The application information is first viewed on a Landing Page (LP) - a page structured with the objective of converting visitors into registered users in the system.

User registered and logged, then it is possible to navigate between the features available in the system.

## Tests

Present test plans (software tests, heuristic tests or usability tests) in addition to test records performed in your web application. (Module B - Sprint 1)