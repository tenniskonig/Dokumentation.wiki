# Tenniskönig

### Table of Contents

1. [Introduction](#1-introduction) 

   1.1 [Purpose](#11-purpose)

   1.2 [Scope](#12-scope) 

   1.3 [Definitions, Acronyms, and Abbreviations](#13-definitions-acronyms-and-abbreviations) 

   1.4 [References](#14-references)

   1.5 [Overview](#15-overview) 

2. [Overall Description](#2-overall-description)

3. [Specific Requirements](#3-specific-requirements)

   3.1 [Functionality - Website](#31-functionality-website) 

   3.2 [Usability](#32-usability)

   3.3 [Reliability](#33-reliability)

   3.4 [Performance](#34-performance)

   3.5 [Supportability](#35-supportability)

   3.6 [Design Constraints](#36-design-constraints)

   3.7 [On-line User Documentation and Help System Requirements](#37-on-line-user-documentation-and-help-system-requirements)

   3.8 [Purchased Components](#38-purchased-components)

   3.9 [Interfaces](#39-interfaces)

   3.9.1 [User Interfaces](#391-user-interfaces)

   3.9.2 [Hardware Interfaces](#392-hardware-interfaces)

   3.9.3 [Software Interfaces](#393-software-interfaces)

   3.9.4 [Communications Interfaces](#394-communications-interfaces)

   3.10 [Licensing Requirements](#310-licensing-requirements)

   3.11 [Legal, Copyright, and Other Notices](#311-legal-copyright-and-other-notices)

   3.12 [Applicable Standards](#312-applicable-standards)

4. [Supporting Information](#4-supporting-information)


# 1. Introduction

## 1.1 Purpose

The purpose of this document is to provide a general overview and a detailed
description of the Tenniskönig project. In order of achieving this, it
explains the general vision or rather the purpose and all the features of
the product. This document offers insights into the system, its interfaces
and the constraints of the product.

## 1.2 Scope


This document is designed for internal use only and will outline the
development process of the project. An overview of the features and modules
of the product are documented in the use case diagram (Overall Description).

## 1.3 Definitions, Acronyms, and Abbreviations

| Abbrevation | Description                            |
| ----------- | -------------------------------------- |
| API         | Application programming interface      |
| MVC         | Model View Controller                  |
| REST        | Representational state transfer        |
| SDK         | Software development kit               |
| SRS         | Software Requirements Specification    |
| UC          | Use Case                               |
| VCS         | Version Control System                 |
| n/a         | not applicable                         |
| tbd         | to be determined                       |

## 1.4 References


| Blog                | <https://tenniskoenig.blogspot.com/>       |
|---------------------|--------------------------------------------|
| GitHub-Organization | <https://github.com/tenniskonig>           |
|---------------------|--------------------------------------------|
|Backend-Repository   | <https://github.com/tenniskonig/backend>   |
|---------------------|--------------------------------------------|
|Frontend-Repository  | <https://github.com/tenniskonig/frontend>  |

## 1.5 Overview


The following chapters contain our vision and perspective in the Overall
Description based on the use case diagram as well as more detailed software
requirements.

## 2 Overall Description


The Website is developed for a local tennis-club. The children can insert their games,
for each game they get points. At the end of the year the child how play the most tennis over the summer is honored. This should give the children an incentive to play more tennis. At the moment the kids write their games in tables and
the high score-table have to be calculated manually. With our we application this table should be built
automatically and so every visitor of the website could see it and no more paper and tables are need. The rules for
the competition are given by the tennis-club. If somebody write down an
incorrect game, the result is a downgrade of his points. So the website need
an admin which have the right to give those downgrade.

>   Product perspective

>   Product functions

![UseCaseDiagram](https://github.com/Marv1104/Tenniskoenig/blob/master/documentation/Use_Case_Diagram.png)

####   Technologies

-   IDE: IntellijID

-   Version-Control: GitHub

-   Scrum-Board: Jira

####   User characteristics

The user must be a children under the age of 18 And must be a member of the
tennis-club.

# 3. Specific Requirements 


## 3.1 Functionality - Website


-   Create match

-   Matches overview

-   Edit matches (Admins)

-   Register player

-   Instruction (?)

## 3.2 Usability 


The user should know how to use a website. No additional requirements are
needed as the website is more self-explanatory.

## 3.3 Reliability 

(tbd)

## 3.4 Performance


#### Response time
The response time of our web application should be as low as possible.

#### Capacity
The system should be capable to manage a minimum of 50 users. As the application will be only used locally the user are restricted by the members of the tennis club.

## 3.5 Supportability


In order to maintain supportability and readability of our code. We will follow the clean code standard as far as possible (see below).

In order to test language and platform versions, a continuous integration service is required which runs tests on combinations of platform and language versions.

## 3.6 Design Constraints


Our Web application should implement the MVC pattern.

## 3.7 On-line User Documentation and Help System Requirements

As the whole website will be built in an intuitive design, it should be
self-explanatory. But if there are any question we will have an separate blog
where users can find information.

## 3.8 Purchased Components


(n/a)

## 3.9 Interfaces


### 3.9.1 User Interfaces

-   Dashboard, (startpage) shows each player all his matches

-   Admin-Dashboard, for Admins to edit all matches

-   CreateMatch, to create a new match

-   Profilsite, to manage your profile

-   Information shows the current high score list and the official rules

-   Registration, to create a new account

### 3.9.2 Hardware Interfaces

(tbd)

### 3.9.3 Software Interfaces

The Tenniskönig website should run on all modern browser on computers and mobile
phones.

### 3.9.4 Communications Interfaces

The client will connect to the server over HTTPS (port 443) or HTTP (port 80).
As the server will only be reachable locally there shouldn't be a security issue
with the unencrypted connection over HTTP.

### 3.10 Licensing Requirements


(tbd)

### 3.11 Legal, Copyright, and Other Notices


>   The "Tenniskönig" team will not take any responsibility for incorrect bills or
>   lost data. The "Tenniskönig" logo may only be used for the official "Tenniskönig"
>   web application.

### 3.12 Applicable Standards


The following Clean Code standards are going to be applied to the code as
far as possible:

1.  Follow a consistent coding standard ([Google Java Style
    Guide](https://google.github.io/styleguide/javaguide.html))

2.  Name variables and methods properly, long names are allowed

3.  Comments used to navigate through the code but not polluting it

4.  No hard-coded strings

5.  Design patterns integration

6.  Each method does one thing and does it well

7.  No premature optimization

>   If you need more information about the golden rules of clean code, follow
>   this link: <http://shhetri.github.io/clean-code/#/>

# 4. Supporting Information

(tbd)


