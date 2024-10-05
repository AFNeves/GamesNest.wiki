# ER: Requirements Specification Component

GamesNest is an online marketplace designed for gamers to easily and securely buy digital game keys for platforms like Steam, Epic Games, and Origin. With a clean, user-friendly interface, it simplifies the shopping experience by offering essential features like reviews, personalized recommendations, and secure payments. Tailored for both casual and advanced users, GamesNest prioritizes accessibility and efficiency, making it the go-to platform for hassle-free game purchases.

## A1: Project Presentation

### Goals, Business Context, Motivation and Main Features.

GamesNest is a platform being developed to provide a user-friendly experience for purchasing digital video game keys. Drawing inspiration from successful platforms like Eneba and G2A, GamesNest is designed to offer gamers a secure and efficient marketplace where they can buy game keys for popular platforms such as Steam, Epic Games, and Origin.

GamesNest was created to simplify the cluttered and overwhelming design of many digital game key marketplaces. Unlike platforms that overwhelm users with distracting upsells, GamesNest focuses on a clean, easy-to-navigate interface. Designed for user comfort, especially for those with ADHD, it offers a streamlined marketplace with key features like product reviews, recommendations, and personalized interfaces to improve the shopping experience.

The goal of GamesNest is to create an online shop tailored to the needs of video game enthusiasts, incorporating essential e-commerce functionalities. It will offer features that cater to both casual buyers and advanced users, with different levels of access based on the user type.

Key features of GamesNest will include user registration and login, profile management, and a secure shopping cart system. The platform will serve both buyers and administrators, supporting account management, product browsing, and order tracking, as well as providing tools for effective system administration.

GamesNest will offer various features tailored to different user groups. Visitor users can browse products and manage shopping carts but cannot place orders. Authenticated users (those who have registered and logged in) will have access to additional features such as secure checkouts, creating and managing wishlists, reviewing products, receiving personalized recommendations, and reporting inappropriate content. They will also be able to track and cancel orders, and receive notifications about payment status, price changes, and order updates. Administrators will manage product listings, user purchases, order statuses, sales data, discounts, and system reports.

The platform’s business rules and technical requirements focus on delivering a smooth user experience. Deleted accounts will have their reviews anonymized. The system will ensure response times under 2 seconds, robust error handling, and scalability for growth. Accessibility is prioritized to support users of all abilities across various browsers, ensuring a high-performance and inclusive platform.

## A2: Actors and User stories

This artifact contains the specification of the actors and their user stories. It outlines the key roles interacting with the system and describes the essential user interactions, helping guide the development team in prioritizing and estimating the effort required for implementation.

### 1. Actors

The following actor diagram and accompanying table provide a detailed overview of the various actors interacting with the GamesNest system, outlining their roles and responsibilities within the platform.

![image](uploads/8bf54d27ecc74f02a2cbf534647e8944/image.png)

**Figure 1:** GamesNest Actors

| Identifier                   | Description                                                                                                        |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| User                         | A default user that has access to public information.                                                              |
| Visitors                     | Users that can register themselves on the platform or Log-In in the system.                                        |
| Authenticated User           | Registered users who can log in, make purchases, manage profiles, and access personalized features.                |
| Administrator                | System administrators responsible for managing the platform, including products, users, and orders.                |
| Payment Gateway API          | External service that processes payments securely during transactions between buyers and the platform.             |
| Authentication Proviader API | External service that handles user authentication and sign-in through third-party providers (e.g., Google, Steam). |

**Table 1:** GamesNest Actors Description

### 2. User Stories

The following section outlines the user stories for each actor in the system, detailing their interactions with the platform and highlighting the key functionalities they require to achieve their goals.

#### 2.1. User

#### 2.2. Visitors

#### 2.3. Authenticated User

#### 2.4. Administrator

> User stories organized by actor.  
> For each actor, a table containing a line for each user story, and for each user story: an identifier, a name, a priority, and a description (following the recommended pattern).
> Below is a template for presenting the user stories.

| Identifier   | Name      | Priority    | Responsible        | Description                                           |
| ------------ | --------- | ----------- | ------------------ | ----------------------------------------------------- |
|  US01        | US Name 1 | High        | Ana Alice          | As an \<actor\>, I want to \<what\>, so that \<why\>. |
|  US02        | US Name 2 | Medium      | John Silva         | As an \<actor\>, I want to \<what\>, so that \<why\>. |
|  US03        | US Name 3 | Low         | Francisco Alves    | As an \<actor\>, I want to \<what\>, so that \<why\>. |

### 3. Supplementary Requirements

> Section including business rules, technical requirements, and restrictions.  
> For each subsection, a table containing identifiers, names, and descriptions for each requirement.

#### 3.1. Business rules

#### 3.2. Technical requirements

#### 3.3. Restrictions


---


## A3: Information Architecture

> Brief presentation of the artifact goals.


### 1. Sitemap

> Sitemap presenting the overall structure of the web application.  
> Each page must be identified in the sitemap.  
> Multiple instances of the same page (e.g. student profile in SIGARRA) are presented as page stacks.


### 2. Wireframes

> Wireframes for, at least, two main pages of the web application.
> Do not include trivial use cases (e.g. about page, contacts).


#### UIxx: Page Name

#### UIxx: Page Name


---


## Revision history

Changes made to the first submission:
1. Item 1
1. ...

***
GROUPYYgg, DD/MM/20YY

* Group member 1 name, email (Editor)
* Group member 2 name, email
* ...