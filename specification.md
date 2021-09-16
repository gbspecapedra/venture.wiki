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

* RF01 - The system should allow any user, registered or not, to view public player profiles through a link.
* RF02 - The system should allow users to log in with the possibility of registering a new user autonomously by people who are not yet registered.
* RF03 - The system should allow controlling of access to the various functionalities from user profiles, such as the following: administrator, moderator and player.
* RF04 - The system should allow the user to access an exclusive dashboard and view all the games created and all in which they are participating.
* RF05 - The system must allow the user to access the game to play.
* RF06 - The system should allow the user to edit a public player profile.
* RF07 - The system should allow the user to participate in forum discussions.
* RF08 - The system should allow the administrator and moderator to register players.
* RF09 - The system should allow the moderator to create/edit/remove game guides.
* RF10 - The system should allow the moderator to ban a player for a period according to their conduct in the forum.
* RF11 - The system should allow the administrator to edit/remove a player.
* RF12 - The system should allow the administrator to manage permissions.
* RF13 - The system should allow the administrator to obtain the list of registered players per week.
* RF14 - The system should allow the administrator to obtain the list of active players per week.
* RF15 - The system should allow the administrator to obtain the list of registered players per month.
* RF16 - The system should allow the administrator to obtain the list of players banned for misconduct.
* RF17 - The system should allow the administrator to obtain the list of visitors on the home page.

### Non-functional Requirements (RNF)

* RNF01 - The system must be 100% web compatible, using browsers as clients and web servers as the application provisioning and data storage environment.
* RNF02 - The system interface must present an advanced level of adaptation to mobile devices, being correctly presented on tablets and cell phones, in addition to desktops.
* RNF03 - The system must feature integration with OAuth-based authentication servers for new user registration.
* RNF04 - User passwords must be stored encrypted.
* RNF05 - The system must have at least one main navigation tool that gives access to all the functionalities that the system provides.
* RNF06 - The system must be structured with at least 4 entities for which complete registration screens must be provided complying with the following items:
 * The screen should offer all CRUD operations (Create/Retrieve/Update/Delete);
 * The screen must provide data export functionality in Excel or PDF format;
 * In the registration fields that are associated with other entities in the system, a lookup mechanism for the data of the other entity must be provided, in addition to the possibility of informing the respective code of the associated entity.
* RNF07 - The system must present at least one feature for registering two associated entities (master/detail) on the same screen.
* RNF08 - The system must have at least four additional features. Each additional functionality must be handled on a screen distinct from the others.
* RNF09 - The system must have at least one feature that presents the system statistics graphically, showing at least 5 indicators.
* RNF10 - The system must be developed with:
 * Front End: JavaScript with ECMAScript and TypeScript. Using the React.js interface library and the Next.js framework;
 * Back End: Node.js with ECMAScript and TypeScript. Using the Adonis.js framework;
 * Banco de Dados: Postgres Relational Object Database;
 * Deploy: Front end at Vercel, Back end and database at Heroku.
* RNF11 - For the development of the system, a ready-made platform for managing content sites such as Wordpress, Drupal, Joomla or similar cannot be used.

### Business Rules (RN)

* RN01 - It is not allowed to register more than one user with the same email.
* RN02 - It is not allowed to register user without e-mail.
* RN03 - User password must be at least 8 characters long.
* RN04 - The user needs to be authenticated in the application to access the dashboard.

### Limitations and Restrictions (LR)

* LR01 - The system interface will not offer advanced level of adaptation to Internet Explorer browsers in any version.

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