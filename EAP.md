# EAP: Architecture Specification and Prototype

GamesNest is an online marketplace designed for gamers to easily and securely buy digital game keys for platforms like Steam, Epic Games, and Origin. A clean, user-friendly interface, simplifies the shopping experience by offering essential features like reviews, personalized recommendations, and secure payments. Tailored for casual and advanced users, GamesNest prioritizes accessibility and efficiency, making it the go-to platform for hassle-free game purchases.

## A7: Web Resources Specification

The objective of A7: Web Resources Specification is to define the architecture of the web application to be developed. This includes organizing resources into groups, detailing the properties of each resource, and specifying the required format for JSON responses. The provided specification will comply with the OpenAPI standard in YAML format.

### 1. Overview

Below is a concise analysis of the web application, structured by its primary modules. Each module encapsulates a core area of functionality, ensuring a clear separation of concerns and streamlined development. The specific web resources associated with each module are defined in detail in the **OpenAPI specification** section.

| **Module** | **Name**                                  | **Description**                                                             |
|------------|-------------------------------------------|-----------------------------------------------------------------------------|
| M01        | Authentication and Individual Profile    | Handles user login, registration, profile viewing, and editing functionality. |
| M02        | Reviews, Wishlist, and Shopping Cart     | Manages product reviews, wishlists, and shopping cart actions.              |
| M03        | User Administration and Static Pages     | Provides user administration tools and static page management.              |
| M04        | Product and Product Keys                 | Handles product listings, details, and key assignment functionality.        |
| M05        | Discounts and Promotions                 | Manages creation and application of discounts and promotional offers.       |
| M06        | Orders and Transactions                  | Covers order placement, transaction management, and payment processing.     |

**Table 1:** GamesNest OpenAPI Modules

### 2. Permissions

The API specifies distinct access levels for different resources to ensure appropriate authorization and security:

| **Permission** | **Description**                               |
|----------------|-----------------------------------------------|
| **PUB**        | Unauthenticated users without privileges.     |
| **OWN**        | Authenticated users owning the resource.      |
| **ADM**        | System administrators.                        |
| **USR**        | Authenticated users with privileges           |

**Table 2:** GamesNest OpenAPI Permissions

### 3. OpenAPI Specification

The OpenAPI specification below provides a comprehensive YAML description of the web application's web resources, ensuring clarity and consistency for API consumers and developers.

For the latest and most detailed version, refer to the official YAML file in the group's repository: [GamesNest OpenAPI Specification](https://github.com/AFNeves/GamesNest/blob/main/public/openapi/a7_openapi.yaml)

```yaml
openapi: '3.0.0'

info:
  version: '1.0'
  title: 'LBAW GamesNest Web API'
  description: 'Web Resources Specification (A7) for GamesNest'

servers:
  - url: https://api.server.test/v1
    description: Production server

externalDocs:
  description: Find more info here.
  url: https://web.fe.up.pt/~ssn/wiki/teach/lbaw/medialib/a07

tags:
  - name: 'M01: Authentication and Individual Profile'
  - name: 'M02: Reviews, Wishlist and Shopping Cart'
  - name: 'M03: User Administration and Static pages'
  - name: 'M04: Product and Product Keys'
  - name: 'M05: Discounts and Promotions'
  - name: 'M06: Orders and Transactions'

paths:
  /login:
    get:
      operationId: R101
      summary: 'R101: Login Form'
      description: 'Provide login form. Access: PUB'
      tags:
        - 'M01: Authentication and Individual Profile'
      responses:
        '200':
          description: 'Ok. Show Log-in UI'
    post:
      operationId: R102
      summary: 'R102: Login Action'
      description: 'Processes the login form submission. Access: PUB'
      tags:
        - 'M01: Authentication and Individual Profile'

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:
                  type: string
                password:
                  type: string
              required:
                - email
                - password

      responses:
        '302':
          description: 'Redirect after processing the login credentials.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful authentication. Redirect to user profile.'
                  value: '/home'
                302Error:
                  description: 'Failed authentication. Redirect to login form.'
                  value: '/login'

        '401':
          description: 'Unauthorized. Login failed due to incorrect credentials.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: 'Invalid email or password.'
  /logout:
    get:
      operationId: R103
      summary: 'R103: Logout Action'
      description: 'Logout the current authenticated user. Access: USR, ADM'
      tags:
        - 'M01: Authentication and Individual Profile'
      responses:
        '302':
          description: 'Redirect after processing logout.'
          headers:
            Location:
              schema:
                type: string
  
             
  /register:
    get:
      operationId: R104
      summary: 'R104: Register Form'
      description: 'Provide new user registration form. Access: PUB'
      tags:
        - 'M01: Authentication and Individual Profile'
      responses:
        '200':
          description: 'Ok. Show Sign-Up UI'
    post:
      operationId: R105
      summary: 'R105: Register Action'
      description: 'Processes the new user registration form submission. Access: PUB'
      tags:
        - 'M01: Authentication and Individual Profile'

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                first_name:
                  type: string
                last_name:
                  type: string
                username:
                  type: string
                password:
                  type: string
                  format: password
                email:
                  type: string
              required:
                - first_name
                - last_name
                - username
                - email
                - password

      responses:
        '302':
          description: 'Redirect after processing the new user information.'
          headers:
            Location:
              schema:
                type: string
          
  /profile/{id}:
    get:
      operationId: R106
      summary: 'R106: View user profile'
      description: 'Show the individual user profile. Access: OWN, ADM'
      tags:
        - 'M01: Authentication and Individual Profile'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        '200':
          description: 'Successfully retrieved the user profile.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: integer
                  first_name:
                    type: string
                  last_name:
                    type: string
                  username:
                    type: string
                  email:
                    type: string
                  created_at:
                    type: string
                    format: date-time
                  updated_at:
                    type: string
                    format: date-time

  /profile/{id}/edit_profile:
    get:
      operationId: R107
      summary: 'R107: Edit Profile Form'
      description: 'Retrieve the form to edit an user profile. Access: OWN, ADM'
      tags:
        - 'M01: Authentication and Individual Profile'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        '200':
          description: 'Ok. Show Edit Profile UI with current data.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  first_name:
                    type: string
                  last_name:
                    type: string
                  username:
                    type: string
                  email:
                    type: string
                  password:
                    type: string
                    format: password
                  password_confirmation:
                    type: string
                    format: password
                required:
                  - first_name
                  - last_name
                  - username
                  - email

              

    post:
      operationId: R108
      summary: 'R108: Edit Action'
      description: 'Processes the edit profile form submission. Access: OWN, ADM'
      tags:
        - 'M01: Authentication and Individual Profile'
      requestBody:  
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                first_name:
                  type: string
                last_name:
                  type: string
                username:
                  type: string
                email:
                  type: string
                password:
                  type: string
                  format: password
                
      responses:
        '302':
          description: 'Redirect after processing the edit profile.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful editing. Redirect to user updated profile.'
                  value: '/profile/{id}'
                302Failure:
                  description: 'Failed editing. Redirect to profile.'
                  value: '/profile/{id}'
        '400':
          description: 'Bad request. Missing or invalid required fields.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string

        '409':
          description: 'Conflict. User with this email already exists.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string


  /products/{id}:
    get:
      operationId: R401
      summary: 'R401: View game'
      description: 'Show the individual game page. Access: PUB'
      tags:
        - 'M04: Product and Product Keys'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        '200':
          description: 'Ok. Show Game page'
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: integer
                  title:
                    type: string
                  description:
                    type: string
                  images:
                    type: string
                  type:
                    type: string
                  platform:
                    type: string
                  region:
                    type: string
                  price:
                    type: number
                  rating:
                    type: number
                  visibility:
                    type: boolean
                example:
                  - id: 1
                    title: FIFA 25 Steam Europe
                    description: Most recent FIFA.
                    images: /images/1
                    type: MP3
                    platform: Steam
                    region: Europe
                    price: 49,99
                    rating: 4,3
                    visibility: True

  /products:
    get:
      operationId: R402
      summary: '402: Search Games'
      description: 'Searches for games and returns the results as JSON. Access: PUB.'
      tags:
        - 'M04: Product and Product Keys'
      parameters:
        - in: query
          name: query
          description: String to use for full-text search
          schema:
            type: string
          required: false

      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: integer
                    title:
                      type: string
                    description:
                      type: string
                    images:
                      type: string
                    type:
                      type: string
                    platform:
                      type: string
                    region:
                      type: string
                    price:
                      type: number
                    rating:
                      type: number
                    visibility:
                      type: boolean
                example:
                  - id: 1
                    title: FIFA 25 Steam Europe
                    description: Most recent FIFA.
                    images: /images/1
                    type: MP3
                    platform: Steam
                    region: Europe
                    price: 49,99
                    rating: 4,3
                    visibility: True

  /orders/{id}:
    get:
      operationId: R601
      summary: 'R601: View all orders from an user'
      description: 'Retrieve a list of all orders, filtered by user ID. Access: OWN, ADM'
      tags:
        - 'M06: Orders and Transactions'
      parameters:
        - in: query
          name: userId
          schema:
            type: integer
          required: false
      responses:
        '200':
          description: 'Ok. A list of orders is returned'
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    orderId:
                      type: integer
                    userId:
                      type: integer
                    orderDate:
                      type: string
                      format: date-time
                    totalAmount:
                      type: number
                      format: float
                    status:
                      type: string
                    currency:
                      type: string
                    items:
                      type: array
                      items:
                        type: object
                        properties:
                          itemId:
                            type: integer
                          title:
                            type: string
                          quantity:
                            type: integer
                          price:
                            type: number
                            format: float

  /order/{id}/details:
    get:
      operationId: R602
      summary: 'R602: View Order Details'
      description: 'View details of an order. Access: OWN, ADM'
      tags:
        - 'M06: Orders and Transactions'
      parameters:
        - in: query
          name: userId
          schema:
            type: integer
          required: false
      responses:
        '200':
          description: 'Ok. Order details are returned.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  orderId:
                    type: integer
                  userId:
                    type: integer
                  orderDate:
                    type: string
                    format: date-time
                  totalAmount:
                    type: number
                    format: float
                  status:
                    type: string
                  keys:
                    type: array
                    items:
                      type: object
                      properties:
                        key_id:
                          type: integer
                        key:
                          type: string
                        game_id:
                          type: string
                        quantity:
                          type: integer
                        price:
                          type: number
                          format: float
        

  /keys/{id}:
    get:
      operationId: R403
      summary: 'R403: View own keys'
      description: 'Retrieve a list of all key, filtered by user ID. Access: OWN, ADM'
      tags:
        - 'M04: Product and Product Keys'
      parameters:
        - in: query
          name: userId
          schema:
            type: integer
          required: false
      responses:
        '200':
          description: 'Ok. A list of keys is returned'
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    keyId:
                      type: integer
                    productId:
                      type: integer
                    key:
                      type: string
                    productName:
                      type: string
                    orderDate:
                      type: string
                      format: date
                    orderId:
                      type: integer


  /view_cart:
    get:
      operationId: R201
      summary: 'R201: View Shopping Cart'
      description: 'Show items currently in the shopping cart. Access: OWN'
      tags:
        - 'M02: Reviews, Wishlist and Shopping Cart'
      parameters:
        - in: query
          name: userId
          schema:
            type: integer
          description: 'The ID of the user to retrieve the shopping cart for.'
          required: true
      responses:
        '200':
          description: 'Ok. Shopping cart contents is shown.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  items:
                    type: array
                    items:
                      type: object
                      properties:
                        itemId:
                          type: integer
                        title:
                          type: string
                        quantity:
                          type: integer
                        price:
                          type: number
                          format: float
                        totalPrice:
                          type: number
                          format: float
                  cartTotal:
                    type: number
                    format: float
                example:
                  items:
                    - itemId: 1
                      title: Fifa 25
                      quantity: 2
                      price: 29.99
                      totalPrice: 59.98
                  cartTotal: 59.98

    put:
      operationId: R202
      summary: 'R202: Editing Shopping Cart action'
      description: 'Edit items currently in the shopping cart. Access: OWN'
      tags:
        - 'M02: Reviews, Wishlist and Shopping Cart'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                items:
                  type: array
                  items:
                    type: object
                    properties:
                      itemId:
                        type: integer
                      title:
                        type: string
                      quantity:
                        type: integer
                      price:
                        type: number
                        format: float
                      totalPrice:
                        type: number
                        format: float
                cartTotal:
                  type: number
                  format: float
              example:
                items:
                  - itemId: 1
                    title: Fifa 25
                    quantity: 2
                    price: 29.99
                    totalPrice: 59.98
                cartTotal: 59.98
      responses:
        '302':
          description: 'Redirect after processing the cart edit.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful editing. Redirect to the updated cart.'
                  value: '/view_cart'
                302Failure:
                  description: 'Failed editing. Redirect to profile.'
                  value: '/view_cart'

  /checkout:
    get:
      operationId: R203
      summary: 'R202: Checkout items on Shopping Cart'
      description: 'Show items currently in the shopping cart and possible payment methods. Access: OWN'
      tags:
        - 'M02: Reviews, Wishlist and Shopping Cart'
      parameters:
        - in: query
          name: userId
          schema:
            type: integer
          description: 'The ID of the user to retrieve the shopping cart for.'
          required: true
      responses:
        '200':
          description: 'Ok. Shopping cart and payment methods contents is shown.'
          content:
            application/json:
              schema:
                type: object
                properties:
                  items:
                    type: array
                    items:
                      type: object
                      properties:
                        itemId:
                          type: integer
                        title:
                          type: string
                        quantity:
                          type: integer
                        price:
                          type: number
                          format: float
                        totalPrice:
                          type: number
                          format: float
                  cartTotal:
                    type: number
                    format: float
                  availablePaymentMethods:
                    type: array
                    items:
                      type: string
                      enum: [ 'Card', 'PayPal', 'MBWay', 'Revolut' ]
                example:
                  items:
                    - itemId: 1
                      title: Fifa 25
                      quantity: 2
                      price: 29.99
                      totalPrice: 59.98
                  cartTotal: 59.98
```

## A8: Vertical Prototype

The vertical prototype demonstrates the implementation of essential features, covering both general and specific requirements of the GamesNest platform.

### 1. Implemented Features

#### 1.1. Implemented User Stories

The following user stories have been implemented as part of the vertical prototype, ensuring core functionality and a seamless user experience.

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

**Table 3:** GamesNest Implemented User Stories

#### 1.2. Implemented Web Resources

Below is a summary table of the implemented web resources, detailing their resource IDs and corresponding endpoint URLs:

| Resource ID | URL                                   |
|-------------|---------------------------------------|
| R101        | GET /login                            |
| R102        | POST /login                           |
| R103        | GET /logout                           |
| R104        | GET /register                         |
| R105        | POST /register                        |
| R106        | GET /profile/{id}                     |
| R107        | GET /profile/{id}/edit_profile        |
| R108        | POST /profile/{id}/edit_profile       |

**Table 4:** M01: Authentication and Individual Profile

| Resource ID | URL              |
|-------------|------------------|
| R201        | GET /view_cart   |
| R202        | PUT /view_cart   |
| R203        | GET /checkout    |

**Table 5:** M02: Reviews, Wishlist, and Shopping Cart

| Resource ID | URL                   |
|-------------|-----------------------|
| R401        | GET /products/{id}    |
| R402        | GET /products         |
| R403        | GET /keys/{id}        |

**Table 6:** M04: Product and Product Keys

| Resource ID | URL                      |
|-------------|--------------------------|
| R601        | GET /orders/{id}         |
| R602        | GET /order/{id}/details  |

**Table 7:** M06: Orders and Transactions

### 2. Prototype

#### Demo Credentials

To facilitate testing and demonstration, you may use the following credentials:

- **Administrator:**  
  - Email: `tiagocunha@admin.com`  
  - Password: `FETiago24CunhaUP`
- **Regular User:**  
  - Email: `tiagocunha@client.com`  
  - Password: `FETiago24CunhaUP`

#### Source Code

The submitted version of the vertical prototype is available at the following repository and commit:

[https://github.com/AFNeves/GamesNest/tree/b9da77a6682483a9f3b45c10097d050fbc9ebefb](https://github.com/AFNeves/GamesNest/tree/b9da77a6682483a9f3b45c10097d050fbc9ebefb)

***
GROUP24105, 28/11/2024

* Afonso Neves, up202108884@up.pt (Editor)
* André Pinto, up202108856@up.pt
* Beatriz Oliveira, up202204353@up.pt
* Victor Velasco, up202401431@up.pt
