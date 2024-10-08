# ER: Requirements Specification Component

GamesNest is an online marketplace designed for gamers to easily and securely buy digital game keys for platforms like Steam, Epic Games, and Origin. A clean, user-friendly interface, simplifies the shopping experience by offering essential features like reviews, personalized recommendations, and secure payments. Tailored for casual and advanced users, GamesNest prioritizes accessibility and efficiency, making it the go-to platform for hassle-free game purchases.

## A1: Project Presentation

### Goals, Business Context, Motivation, and Main Features.

GamesNest is a platform being developed to provide a user-friendly experience for purchasing digital video game keys. Drawing inspiration from successful platforms like Eneba and G2A, GamesNest is designed to offer gamers a secure and efficient marketplace where they can buy game keys for popular platforms such as Steam, Epic Games, and Origin.

GamesNest was created to simplify the cluttered and overwhelming design of many digital game key marketplaces. Unlike platforms that overwhelm users with distracting upsells, GamesNest focuses on a clean, easy-to-navigate interface. Designed for user comfort, especially for those with ADHD, it offers a streamlined marketplace with key features like product reviews, recommendations, and personalized interfaces to improve the shopping experience.

The goal of GamesNest is to create an online shop tailored to the needs of video game enthusiasts, incorporating essential e-commerce functionalities. It will offer features that cater to both casual buyers and advanced users, with different levels of access based on the user type.

Key features of GamesNest will include user registration and login, profile management, and a secure shopping cart system. The platform will serve both buyers and administrators, supporting account management, product browsing, and order tracking, as well as providing tools for effective system administration.

GamesNest will offer various features tailored to different user groups. Visitor users can browse products and manage shopping carts but cannot place orders. Authenticated users (those who have registered and logged in) will have access to additional features such as secure checkouts, creating and managing wishlists, reviewing products, receiving personalized recommendations, and reporting inappropriate content. They will also be able to track and cancel orders and receive notifications about payment status, price changes, and order updates. Administrators will manage product listings, user purchases, order statuses, sales data, discounts, and system reports.

The platform’s business rules and technical requirements focus on delivering a smooth user experience. Deleted accounts will have their reviews anonymized. The system will ensure response times under 2 seconds, robust error handling, and scalability for growth. Accessibility is prioritized to support users of all abilities across various browsers, ensuring a high-performance and inclusive platform.

## A2: Actors and User Stories

This artifact contains the specifications of the actors and their user stories. It outlines the key roles interacting with the system and describes the essential user interactions, helping guide the development team in prioritizing and estimating the effort required for implementation.

### 1. Actors

The following actor diagram and accompanying table provide a detailed overview of the various actors interacting with the GamesNest system, outlining their roles and responsibilities within the platform.

![image](uploads/8bf54d27ecc74f02a2cbf534647e8944/image.png)

**Figure 1:** GamesNest Actors.

| Identifier                   | Description                                                                                                        |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| User                         | A default user that has access to public information.                                                              |
| Visitors                     | Users that can register themselves on the platform or log in to the system.                                        |
| Authenticated User           | Registered users who can log in, make purchases, manage profiles, and access personalized features.                |
| Administrator                | System administrators responsible for managing the platform, including products, users, and orders.                |
| Payment Gateway API          | External service that processes payments securely during transactions between buyers and the platform.             |
| Authentication Provider API  | External service that handles user authentication and sign-in through third-party providers (e.g., Google, Steam). |

**Table 1:** GamesNest Actors Description.

### 2. User Stories

The following section outlines the user stories for each actor in the system, detailing their interactions with the platform and highlighting the key functionalities they require to achieve their goals.

#### 2.1. User

| Identifier | Name                            | Priority | Responsible | Description                                                                                                                                                                     |
| ---------- | ------------------------------- | -------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| US101      | View Products List              | High     | Afonso      | As a User, I want to be able to view a list of available products, so that I can browse the platform’s offerings and find items of interest.                                    |
| US102      | View Product Details            | High     | Afonso      | As a User, I want to be able to view detailed information about a product, so that I can make an informed decision before purchasing.                                           |
| US103      | Exact Match Search              | High     | André       | As a User, I want to be able to search for products using exact keywords, so that I can find specific games or items quickly and efficiently.                                   |
| US104      | Full-Text Search                | High     | André       | As a User, I want to be able to search for products using keywords or phrases, so that I can explore a variety of results that match my query.                                  |
| US105      | Add Product to Shopping Cart    | High     | André       | As a User, I want to be able to add products to my shopping cart, so that I can gather all the items I plan to purchase in one place before proceeding to checkout.             |
| US106      | Manage Shopping Cart            | High     | André       | As a User, I want to be able to manage the items in my shopping cart, so that I can adjust quantities or remove items as needed before checkout.                                |
| US107      | Browse Product Categories       | Medium   | Afonso      | As a User, I want to browse different product categories, so that I can easily navigate and explore products based on their type or genre.                                      |
| US108      | View Product Reviews            | Medium   | Afonso      | As a User, I want to read reviews written by other customers about a product, so that I can evaluate its quality and suitability based on real user experiences.                |
| US109      | Contextual Error Messages       | Medium   | Afonso      | As a User, I want to receive clear and relevant error messages while interacting with the platform, so I can easily understand what went wrong and how to correct any mistakes. |
| US110      | Search over Multiple Attributes | Medium   | André       | As a User, I want to be able to search for products based on multiple attributes (e.g., title, platform, price), so that I can find products that best match my criteria.       |
| US111      | Search Filtering                | Medium   | André       | As a User, I want to be able to apply filters (e.g., price range, platform, genre) to my search results, so that I can narrow down the results to fit my preferences.           |
| US112      | About US                        | Medium   | Beatriz     | As a User, I want to be able to read information about the platform's history, so that I can understand its background and feel more confident in using the service.            |
| US113      | FAQ                             | Medium   | Beatriz     | As a User, I want to be able to access the FAQ section, so that I can find answers to common questions about the platform and its features.                                     |
| US114      | Main Feature List               | Medium   | Beatriz     | As a User, I want to see a list of the platform’s main features, so that I can understand what the platform offers and how it benefits me as a potential customer.              |
| US115      | Contact Information             | Medium   | Beatriz     | As a User, I want to be able to view the platform’s contact information, so that I can easily reach out if I have questions or encounter issues while using the platform.       |
| US116      | Placeholders in Form Inputs     | Medium   | Beatriz     | As a User, I want to see placeholders in form inputs, so that I can quickly understand what type of information is required.                                                    |
| US117      | Contextual Help                 | Medium   | Victor      | As a User, I want to access contextual help when using the platform, so that I can better understand how to use its features without needing external assistance.               |
| US118      | Ordering of Results             | Low      | André       | As a User, I want to be able to order search results by different criteria, so that I can view products in the order that matters most to me.                                   |
| US119      | Best Sellers                    | Low      | Afonso      | As a User, I want to view a list of best-selling products, so that I can see which items are the most popular based on sales data.                                              |
| US120      | Change Language                 | Low      | Victor      | As a User, I want to be able to change the platform's language, so that I can navigate and interact with the website in my preferred language.                                  |
| US121      | Subscribe to Newsletter         | Low      | Victor      | As a User, I want to be able to subscribe to the website's newsletter, so that I can receive updates, promotions, and news directly to my email.                                |

**Table 2:** User's User Stories

#### 2.2. Visitors

| Identifier | Name         | Priority | Responsible | Description                                                                                                                                                          |
| ---------- | ------------ | -------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| US201      | Login        | High     | Victor      | As a Visitor, I want to be able to log in to the platform, so that I can access my account and utilize the features available to registered users.                   |
| US202      | Registration | High     | Victor      | As a Visitor, I want to be able to register a new account, so that I can become a registered user and access the features specifically available to this user group. |

**Table 3:** Visitor's User Stories

#### 2.3. Authenticated User

| Identifier | Name                             | Priority | Responsible | Description                                                                                                                                                                               |
| ---------- | -------------------------------- | -------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| US301      | Logout                           | High     | Victor      | As an Authenticated User, I want to be able to log out of my account, so that I can ensure my session is securely closed, protecting my personal information on shared or public devices. |
| US302      | View Profile                     | High     | Afonso      | As an Authenticated User, I want to be able to view my profile details (e.g., name, email, profile picture), so that I can review and manage my account information easily.               |
| US303      | Edit Profile                     | High     | Afonso      | As an Authenticated User, I want to be able to edit my profile information (e.g., name, email, and password), so that I can keep my account details up-to-date and secure.                |
| US304      | View Purchase History            | High     | Afonso      | As an Authenticated User, I want to be able to view my purchase history, so that I keep track of all my previous orders.                                                                  |
| US305      | View Key Inventory               | High     | Afonso      | As an Authenticated User, I want to be able to view the keys of the games I have purchased, so that I can review the key I wish to do so.                                                 |
| US306      | Checkout                         | High     | André       | As an Authenticated User, I want to complete the checkout process smoothly, so that I can finalize my purchase and receive the products I’ve selected.                                    |
| US307      | Recover Password                 | Medium   | Afonso      | As an Authenticated User, I want to be able to recover my password, so that I can regain access to my account.                                                                            |
| US308      | Delete Account                   | Medium   | Afonso      | As an Authenticated User, I want to be able to delete my account, so that I can remove all my personal information from the platform.                                                     |
| US309      | Support Profile Picture          | Medium   | Afonso      | As an Authenticated User, I want to be able to upload/change my profile picture, so that I can customize my account and better express my identity within the platform.                   |
| US310      | Track Order                      | Medium   | André       | As an Authenticated User, I want to be able to track my orders, so that I can stay informed about their status and estimated delivery time.                                               |
| US311      | Cancel Order                     | Medium   | André       | As an Authenticated User, I want to be able to cancel my order, so that I can receive a refund if I decide not to complete the purchase.                                                  |
| US312      | Payment Approved                 | Medium   | Beatriz     | As an Authenticated User, I want to receive a notification when my payment is approved, so that I can confirm my order is being processed.                                                |
| US313      | Change in Order Processing Stage | Medium   | Beatriz     | As an Authenticated User, I want to be notified of changes in the processing stage of my order, so that I can stay informed about its status.                                             |
| US314      | Product in Wishlist Available    | Medium   | Beatriz     | As an Authenticated User, I want to receive a notification when a product in my wishlist becomes available, so that I can decide whether to purchase it.                                  |
| US315      | Product on Cart Price Change     | Medium   | Beatriz     | As an Authenticated User, I want to be notified if a product in my shopping cart has gotten a price change, so that I can adjust my purchasing decision accordingly.                      |
| US316      | Product on Wishlist Discounted   | Medium   | Beatriz     | As an Authenticated User, I want to be notified if a product on my wishlist as been marked as discounted, so that I can adjust my purchasing decision accordingly.                        |
| US317      | Review Product                   | Medium   | Beatriz     | As an Authenticated User, I want to be able to write reviews for products I have purchased, so that I can provide helpful feedback to other users.                                        |
| US318      | Edit Review                      | Medium   | Beatriz     | As an Authenticated User, I want to be able to edit my reviews, so that I can update my feedback if I gain new insights or experiences after my initial review.                           |
| US319      | Remove Review                    | Medium   | Beatriz     | As an Authenticated User, I want to be able to remove my reviews, so that I can delete my feedback if I no longer stand by my original statements.                                        |
| US320      | Add Product to Wishlist          | Medium   | Victor      | As an Authenticated User, I want to be able to add products to my wishlist, so that I can save items for future consideration.                                                            |
| US321      | Manage Wishlist                  | Medium   | Victor      | As an Authenticated User, I want to be able to manage my wishlist, so that I can organize or remove items based on my changing preferences.                                               |
| US322      | Have Product Recommendations     | Low      | André       | As an Authenticated User, I want to receive personalized product recommendations, so that I can discover new items that match my interests.                                               |
| US323      | Use Account Credits              | Low      | André       | As an Authenticated User, I want to be able to use my account credits during checkout, so that I can apply them to reduce the total amount of my purchase.                                |
| US324      | Manage Multiple Payment Methods  | Low      | André       | As an Authenticated User, I want to be able to add or remove multiple payment methods, so that I can choose my preferred payment option at checkout.                                      |
| US325      | Appeal for Unblock               | Low      | Afonso      | As an Authenticated User, I want to be able to submit an appeal to request a review of my account status, so that I can potentially regain full access to the platform's features.        |
| US326      | Report Review                    | Low      | Beatriz     | As an Authenticated User, I want to be able to report inappropriate reviews, so that I can help maintain the integrity of the product feedback system.                                    |
| US327      | Preordering Games                | Low      | Beatriz     | As an Authenticated User, I want to be able to preorder upcoming games, so that I can reserve a copy in advance and receive it as soon as it is released.                                 |

**Table 4:** Authenticated User's User Stories

#### 2.4. Administrator

| Identifier | Name                            | Priority | Responsible | Description                                                                                                                                                                 |
| ---------- | ------------------------------- | -------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| US401      | Administer User Accounts        | High     | Afonso      | As an Administrator, I want to be able to search, view, edit, and create user accounts, so that I can manage the user's account database more efficiently.                  |
| US402      | Administrator Accounts          | Medium   | André       | As an Administrator, I want to have a dedicated administrator account, so that I can manage the platform's operations without the limitations of regular user accounts.     |
| US403      | Block and Unblock User Accounts | Medium   | André       | As an Administrator, I want to be able to block and unblock user accounts, so that I can moderate user behavior and ensure platform rules are followed.                     |
| US404      | Delete User Accounts            | Medium   | André       | As an Administrator, I want to be able to delete user accounts, so that I can remove inactive or misconducting users from the platform.                                     |
| US405      | Add / Remove Product Listing    | Medium   | Victor      | As an Administrator, I want to be able to add or remove products from the platform, so that I can manage the catalog and ensure it stays up-to-date.                        |
| US406      | Edit Product Information        | Medium   | Victor      | As an Administrator, I want to be able to edit product information, so that I can ensure the information about a product remains accurate and appealing to users.           |
| US407      | Manage Products Stock           | Medium   | Victor      | As an Administrator, I want to be able to add or remove product keys, so that I can maintain accurate inventory management and ensure the availability of products.         |
| US408      | Manage Product Categories       | Medium   | Victor      | As an Administrator, I want to be able to manage product categories, so that I can organize products effectively for easier navigation.                                     |
| US409      | View Users’ Purchase History    | Medium   | Victor      | As an Administrator, I want to be able to view users’ purchase history, so that I can analyze buying trends and assist with customer service.                               |
| US410      | Manage Order Status             | Medium   | Victor      | As an Administrator, I want to be able to manage the status of orders, so that I can manually update users on their order progress.                                         |
| US411      | View Sales Statistics           | Low      | André       | As an Administrator, I want to view detailed sales statistics, so that I can analyze the platform's financial performance and make informed business decisions.             |
| US412      | Manage Product Discounts        | Low      | Afonso      | As an Administrator, I want to be able to manage product discounts, so that I can create promotional offers and attract more customers.                                     |
| US413      | Manage Reports                  | Low      | Afonso      | As an Administrator, I want to be able to manage reports of inappropriate reviews, so that I can take appropriate actions, such as deleting the review or banning the user. |

**Table 5:** Administrator's User Stories

### 3. Supplementary Requirements

This section contains business rules, technical requirements, and other non-functional requirements of the project.

#### 3.1. Business Rules

| Identifier | Name                       | Description                                                                                                                                                                                                  |
| ---------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| BR01       | Administrator Accounts     | Administrator accounts are distinct from regular user accounts, granting full control over the platform, except they cannot purchase products, write reviews, or access users' personal payment information. |
| BR02       | Data Anonymization         | When an account is deleted, all personal data is permanently removed. However, any reviews or shared content from the user will remain anonymously attributed.                                                    |
| BR03       | Pre-Order Policy           | Pre-orders are charged immediately upon purchase, and the game key is delivered on the release date.                                                                                                         |
| BR04       | Review Policy              | Only users who have purchased a product are allowed to leave a review for that product.                                                                                                                      |
| BR05       | Refund Policy              | Refunds are eligible only if the game activation key has not been viewed or accessed by the user.                                                                                                            |
| BR06       | Discount Policy            | Discounts can be applied only once per order, and sale items are not eligible for further discounts.                                                                                                         |
| BR07       | Purchase Limit Policy      | A user is limited to purchasing a specific quantity of the same game key per account to prevent bulk reselling and ensure fair access to all customers.                                                      |
| BR08       | Shopping Cart Validity     | Visitor users' shopping carts expire after 24 hours of inactivity. Registered users’ carts are saved indefinitely until the items are purchased or removed.                                                  |

**Table 6:** GamesNest Business Rules.

#### 3.2. Technical requirements

| Identifier | Name                                  | Description                                                                                                                          |
| ---------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **TR01**	 | **System Performance**                | **The platform must have a response time of less than 2 seconds to ensure smooth and efficient user interactions. <br><br> E-commerce websites thrive on user experience, and delays in loading times can cause frustration and potential cart abandonment. Since GamesNest aims to sell digital game keys, fast response times are vital for both browsing and checkout, ensuring a frictionless experience for users. Studies show that slow websites negatively affect sales and customer retention.** |                                    |
| **TR02**   | **High Availability and Reliability** | **The platform must be available 24/7 with a minimum uptime of 99.9%, including robust error handling for external API failures. <br><br> As GamesNest will serve a global audience, consistent availability is essential for maintaining user satisfaction and preventing revenue loss. Frequent downtime could lead to missed opportunities, especially during peak gaming or sales periods.** |
| **TR03**	 | **Security and Data Protection**      | **All data must be encrypted, personal information securely stored, and user inputs validated to prevent security breaches or attacks. <br><br> Security is paramount for any platform handling personal user data and financial transactions. As GamesNest involves payment gateways and stores sensitive information, the platform must secure user data and ensure compliance with regulations to avoid legal issues and maintain user trust.** |
| TR04       | Accessibility                         | The platform should adhere to web accessibility standards to ensure that people with disabilities can fully use the website, including features like screen reader support and keyboard navigation. |

**Table 7:** GamesNest Technical Rules.

#### 3.3. Restrictions

| Identifier | Name                  | Description                                                                                                                                                                        | 
| ---------- | --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | 
| R01        | Deadlines             | The system must contain all the essential features by the 27th of November. The system must be completely functional by the 18th of December.                                      |
| R02        | Media Types Supported | The platform exclusively supports digital game key sales for platforms like Steam, Epic Games, and Origin. Physical goods or non-game digital products are not available for sale. |

**Table 8:** GamesNest Restrictions.

## A3: Information Architecture

The Information Architecture artifact provides an overview of the system's structure, focusing on content organization and user interface design. It includes a sitemap and wireframes for key screens, helping to identify user requirements, test interfaces, and enable iterative design improvements.

### 1. Sitemap

The GamesNest system is structured into various modules, each serving specific roles for users and administrators. At its core, the **Homepage** connects users to key sections such as **Static Pages** (FAQ, Contact Us, About Us, and Main Features), **Authentication Pages** (Login and Registration), and **Product Browsing Pages** (including Dynamic Promotions, Catalog, Product Page, and Search). Users can manage their purchases through **Purchase Pages** (Checkout and Shopping Cart) and their profiles, orders, key inventory, and wishlists via **User Pages**. **Admin Pages** offer tools for administrators to handle orders, product management, user accounts, and access reports.

![A3_Sitemap](uploads/b737729d9fdcaeff62568216c80e3cd9/A3_Sitemap.png)

### 2. Wireframes

For the GamesNest system, the wireframes for the Homepage and the Product Page are presented in Figures 2 and 3, respectively.

#### UI01: Homepage

![Untitled](uploads/2d8b63453765118d2e90699dcac45894/Untitled.png)

**Figure 2:** GamesNest Homepage.

1. Direct access to the search feature.
2. Trending games section showing on the main page.
3. Access to the categories tab.
4. Arrows to help navigate through the trending games.

#### UI02: Product Page

![ProductPage](uploads/5e15f53019f4dcaf50d699654eb77f68/ProductPage.png)

**Figure 3:** GamesNest Product Page.

1. Breadcrumbs to help to navigate the page.
2. Button to wishlist the product.
3. Button to add the product to the car.
4. Arrows to help navigate through the game preview images.

## Revision History

Here are the changes made to the different submissions of the document:

1. **v1 - Create er**  
   *Afonso Machado Neves, (03/10/2024)*  
   - Added the ER template to the Wiki.

2. **v2 - A1 Product Vision and Motivation**  
   *Afonso Machado Neves, (03/10/2024)*  
   - Added the Product Vision and Motivation to the A1 text.

3. **v3 - Update er**  
   *André Gonçalves Pinto, (03/10/2024)*  
   - Added the Project Goals, Key Features, and Supplementary Requirements to the A1 text.

4. **v4 - A1 user profiles**  
   *Victor Bazaga Velasco, (03/10/2024)*  
   - Added the User Profiles to the A1 text.

5. **v5 - Actors**  
   *André Gonçalves Pinto, (03/10/2024)*  
   - Added the first version of the actor's diagram and table to the Wiki.

6. **v6 - Update and refined er**  
   *Beatriz Filomena Remondes de Oliveira, (04/10/2024)*  
   - Improvements to the A1 text.

7. **v7 - Update to the actors table**  
   *André Gonçalves Pinto, (05/10/2024)*  
   - Added the A2 introduction text.  
   - Added the actor's introduction text.  
   - Updated the actor's diagram and table.

8. **v8 - Fixed the actors table image**  
   *André Gonçalves Pinto, (05/10/2024)*  
   - Fixed a mistake in the actor's table image URL.

9. **v9 - Added User Stories introduction text and fixed actor table naming**  
   *Afonso Machado Neves, (05/10/2024)*  
   - Fixed the actor's table naming mistake.  
   - Added the User Stories introduction text and sections.

10. **v10 - Fix naming mistake**  
    *Afonso Machado Neves, (05/10/2024)*  
    - Fixed a naming mistake.

11. **v11 - Added user stories - Afonso**  
    *Afonso Machado Neves, (07/10/2024)*  
    - Added the first version of the User Stories to the Wiki.

12. **v12 - Some more User Stories added**  
    *André Gonçalves Pinto, (07/10/2024)*  
    - Added the second version of the User Stories to the Wiki.

13. **v13 - Updated users table**  
    *Beatriz Filomena Remondes de Oliveira, (07/10/2024)*  
    - Added the third version of the User Stories to the Wiki.

14. **v14 - Updated table 2.3**  
    *Beatriz Filomena Remondes de Oliveira, (07/10/2024)*  
    - Added the rest of the third version of the User Stories to the Wiki.

15. **v15 - Added the Business Rules**  
    *Afonso Machado Neves, (08/10/2024)*  
    - Added the Business Rules to the Wiki.

16. **v16 - Added Project Restrictions**  
    *Afonso Machado Neves, (08/10/2024)*  
    - Added the Project Restrictions to the Wiki.

17. **v17 - Updated team information**  
    *Afonso Machado Neves, (08/10/2024)*  
    - Updated the team information.

18. **v18 - Added the Technical Requirements**  
    *Afonso Machado Neves, (08/10/2024)*  
    - Added the Technical Requirements to the Wiki.

19. **v19 - Updated the Revision History**  
    *Afonso Machado Neves, (08/10/2024)*  
    - Updated the Revision History with the commits up to v18.

20. **v20 - Updated the Revision History format**
    *Afonso Machado Neves, (08/10/2024)*
    - Updated the Revision History format to the new standard.

21. **v21 - Update er vic**
    *Victor Bazaga Velasco, (08/10/2024)*
    - Added the last version of the User Stories to the Wiki.

22. **v22 - Update Technical Requeriments**
    *Afonso Machado Neves, (08/10/2024)*
    - Added an extra user story to the Authenticated User actor.
    - Improved the Technical Requirements.

23. **v23 - Added the SiteMap and A3 introduction text**
    *Afonso Machado Neves, (08/10/2024)*
    - Added an introduction text to the A3 section.
    - Added the SiteMap image and introductory text to the Wiki.

24. **v24 - Homepage wireframe uploaded**
    *André Gonçalves Pinto, (08/10/2024)*
    - Added an introduction text to the Wireframes section.
    - Added the first Wireframe to the Wiki and its description.

25. **v25 - Uploaded final wireframe**
    *Afonso Machado Neves, (08/10/2024)*
    - Added the second and last Wireframe to the Wiki and its description.

26. **v26 - Update Review History**
    *Afonso Machado Neves, (08/10/2024)*
    - Updated the Revision History with the commits up to v25.

27. **v27 - Final Update**
    *Afonso Machado Neves, (08/10/2024)*
    - Updated the ER document to its final version.

***
GROUP24105, 08/10/2024

* Afonso Neves, up202108884@up.pt (Editor)
* André Pinto, up202108856@up.pt
* Beatriz Oliveira, up202204353@up.pt
* Victor Velasco, up202401431@up.pt
