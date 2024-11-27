# EAP: Architecture Specification and Prototype

GamesNest is an online marketplace designed for gamers to easily and securely buy digital game keys for platforms like Steam, Epic Games, and Origin. A clean, user-friendly interface, simplifies the shopping experience by offering essential features like reviews, personalized recommendations, and secure payments. Tailored for casual and advanced users, GamesNest prioritizes accessibility and efficiency, making it the go-to platform for hassle-free game purchases.

## A7: Web Resources Specification

> Brief presentation of the artifact's goals.

### 1. Overview

A brief analysis of the web application will be presented here, dividing it into the most relevant modules. Each module represents a distinct area of functionality within the system. The necessary resources for each module will be detailed later in the **OpenAPI specification**.


## Modules

| **Module** | **Name**                                  | **Description**                                                             |
|------------|-------------------------------------------|-----------------------------------------------------------------------------|
| M01        | Authentication and Individual Profile    | Handles user login, registration, profile viewing, and editing functionality. |
| M02        | Reviews, Wishlist, and Shopping Cart     | Manages product reviews, wishlists, and shopping cart actions.              |
| M03        | User Administration and Static Pages     | Provides user administration tools and static page management.              |
| M04        | Product and Product Keys                 | Handles product listings, details, and key assignment functionality.        |
| M05        | Discounts and Promotions                 | Manages creation and application of discounts and promotional offers.       |
| M06        | Orders and Transactions                  | Covers order placement, transaction management, and payment processing.     |

### 2. Permissions

> Define the permissions used by each module, necessary to access its data and features.

### 3. OpenAPI Specification

> OpenAPI specification in YAML format to describe the vertical prototype's web resources.

> Link to the `a7_openapi.yaml` file in the group's repository.

```yaml
openapi: 3.0.0

...
```

---

## A8: Vertical prototype

> Brief presentation of the artifact goals.

### 1. Implemented Features

#### 1.1. Implemented User Stories

> Identify the user stories that were implemented in the prototype.

| User Story reference | Name | Priority | Responsible | Description |
|----------------------|------|----------|-------------|-------------|
| US101 | View Products List | High | Afonso | As a User, I want to be able to view a list of available products, so that I can browse the platform’s offerings and find items of interest. |
| US102 | View Product Details | High | Afonso | As a User, I want to be able to view detailed information about a product, so that I can make an informed decision before purchasing. |
| US103 | Exact Match Search | High | Afonso | As a User, I want to be able to search for products using exact keywords, so that I can find specific games or items quickly and efficiently. |
| US104 | Full-Text Search | High | Afonso | As a User, I want to be able to search for products using keywords or phrases, so that I can explore a variety of results that match my query. |
| US105 | Add Product to Shopping Cart | High | Victor | As a User, I want to be able to add products to my shopping cart, so that I can gather all the items I plan to purchase in one place before proceeding to checkout. |
| US106 | Manage Shopping Cart | High | Victor | As a User, I want to be able to manage the items in my shopping cart, so that I can adjust quantities or remove items as needed before checkout. |
| US201 | Login | High | Beatriz | As a Visitor, I want to be able to log in to the platform, so that I can access my account and utilize the features available to registered users. |
| US202 | Registration | High | Beatriz | As a Visitor, I want to be able to register a new account, so that I can become a registered user and access the features specifically available to this user group. |
| US301 | Logout | High | Beatriz | As an Authenticated User, I want to be able to log out of my account, so that I can ensure my session is securely closed, protecting my personal information on shared or public devices. |
| US302 | View Profile | High | André | As an Authenticated User, I want to be able to view my profile details (e.g., name, email, profile picture), so that I can review and manage my account information easily. |
| US303 | Edit Profile | High | André | As an Authenticated User, I want to be able to edit my profile information (e.g., name, email, and password), so that I can keep my account details up-to-date and secure. |
| US304 | View Purchase History | High | André | As an Authenticated User, I want to be able to view my purchase history, so that I keep track of all my previous orders. |
| US305 | View Key Inventory | High | André | As an Authenticated User, I want to be able to view the keys of the games I have purchased, so that I can review the key I wish to do so. |
| US306 | Checkout | High | Victor | As an Authenticated User, I want to complete the checkout process smoothly, so that I can finalize my purchase and receive the products I’ve selected. |
| US401 | Administer User Accounts | High | Afonso | As an Administrator, I want to be able to search, view, edit, and create user accounts, so that I can manage the user's account database more efficiently. |

...

#### 1.2. Implemented Web Resources

> Identify the web resources that were implemented in the prototype.

> Module M01: Module Name

| Web Resource Reference | URL |
|------------------------|-----|
| R01: Web resource name | URL to access the web resource |

...

> Module M02: Module Name

...

### 2. Prototype

> Command to start the Docker image from the group's Container Registry. User credentials necessary to test all features. Link to the source code in the group's Git repository.

---

## Revision History

This section documents the revision history of the database specification, including future updates. As this is the first version of the document, no changes have been made yet.

GROUP24105, 04/11/2024

* Afonso Neves, up202108884@up.pt (Editor)
* André Pinto, up202108856@up.pt
* Beatriz Oliveira, up202204353@up.pt
* Victor Velasco, up202401431@up.pt