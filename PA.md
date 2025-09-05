# PA: Product and Presentation

GamesNest is an online marketplace designed for gamers to easily and securely buy digital game keys for platforms like Steam, Epic Games, and Origin. A clean, user-friendly interface, simplifies the shopping experience by offering essential features like reviews, personalized recommendations, and secure payments. Tailored for casual and advanced users, GamesNest prioritizes accessibility and efficiency, making it the go-to platform for hassle-free game purchases.

## A9: Product

In this section, we provide instructions for installing and running the platform using Docker, along with example credentials for accessing the platform as an administrator or as a regular user. Additionally, we include a table showing the current progress of all user stories.

### 1. Installation

To quickly run GamesNest using Docker, execute the following command:

```bash
docker run -d --name gamesnest -p 8001:80 gitlab.up.pt:5050/lbaw/lbaw2425/lbaw24105
```

This command will:

- Download the latest GamesNest Docker image.
- Start a detached container named `gamesnest`.
- Map port `8001` on your machine to port `80` in the container.

After the container starts, access the platform at [http://localhost:8001](http://localhost:8001).

**Note:** Ensure Docker is installed and running on your system before executing the command.

### 2. Credentials

Below are example credentials for accessing the platform as an administrator or as a regular user. These accounts are intended for demonstration and testing purposes only.

#### 2.1. Administrator Account

| Username     | Password         |
| ------------ | ---------------- |
| TuxCommander | KernelPanic!123  |

**Table 1:** GamesNest Administrator Account

#### 2.2. Test User Accounts

| Username    | Password            |
| ----------- | ------------------- |
| AppleTree   | 1MoreThing...       |
| MusketeerX  | D0geC01nToDaMoon    |
| MacroGates  | W1nd0ws98?NoThanks  |
| ZuckerBro   | MetaVerse4Life$$    |

**Table 2:** GamesNest Test User Accounts

### 3. Implementation Details

#### 3.1 User Stories

The table below shows the current progress of all user stories, including their status and who is responsible for each one.

| Identifier | Name                             | Priority | Responsible | State |
| ---------- | -------------------------------- | -------- | ----------- | ----- |
| US101      | View Products List               | High     | Afonso      | 100%  |
| US102      | View Product Details             | High     | Afonso      | 100%  |
| US103      | Exact Match Search               | High     | Afonso      | 100%  |
| US104      | Full-Text Search                 | High     | Afonso      | 100%  |
| US105      | Add Product to Shopping Cart     | High     | Victor      | 100%  |
| US106      | Manage Shopping Cart             | High     | Victor      | 100%  |
| US107      | Browse Product Categories        | Medium   | André       | 100%  |
| US108      | View Product Reviews             | Medium   | Beatriz     | 100%  |
| US109      | Contextual Error Messages        | Medium   | Afonso      | 100%  |
| US110      | Search over Multiple Attributes  | Medium   | André       | 100%  |
| US111      | Search Filtering                 | Medium   | André       | 100%  |
| US112      | About Us                         | Medium   | Victor      | 100%  |
| US113      | FAQ                              | Medium   | Victor      | 100%  |
| US114      | Main Feature List                | Medium   |             | 0%    |
| US115      | Contact Information              | Medium   | Victor      | 100%  |
| US116      | Placeholders in Form Inputs      | Medium   | Afonso      | 100%  |
| US117      | Contextual Help                  | Medium   | Afonso      | 100%  |
| US118      | Ordering of Results              | Low      |             | 0%    |
| US119      | Best Sellers                     | Low      |             | 0%    |
| US120      | Change Language                  | Low      |             | 0%    |
| US121      | Subscribe to Newsletter          | Low      |             | 0%    |
| US201      | Login                            | High     | Beatriz     | 100%  |
| US202      | Registration                     | High     | Beatriz     | 100%  |
| US301      | Logout                           | High     | Beatriz     | 100%  |
| US302      | View Profile                     | High     | André       | 100%  |
| US303      | Edit Profile                     | High     | André       | 100%  |
| US304      | View Purchase History            | High     | André       | 100%  |
| US305      | View Key Inventory               | High     | André       | 100%  |
| US306      | Checkout                         | High     | Victor      | 80%   |
| US307      | Recover Password                 | Medium   | Beatriz     | 100%  |
| US308      | Delete Account                   | Medium   | Afonso      | 100%  |
| US309      | Support Profile Picture          | Medium   | Afonso      | 100%  |
| US310      | Track Order                      | Medium   | André       | 100%  |
| US311      | Cancel Order                     | Medium   | André       | 100%  |
| US312      | Payment Approved                 | Medium   |             | 0%    |
| US313      | Change in Order Processing Stage | Medium   |             | 0%    |
| US314      | Product in Wishlist Available    | Medium   |             | 0%    |
| US315      | Product on Cart Price Change     | Medium   |             | 0%    |
| US316      | Product on Wishlist Discounted   | Medium   |             | 0%    |
| US317      | Review Product                   | Medium   | Beatriz     | 100%  |
| US318      | Edit Review                      | Medium   | Beatriz     | 100%  |
| US319      | Remove Review                    | Medium   | Beatriz     | 100%  |
| US320      | Add Product to Wishlist          | Medium   | André       | 100%  |
| US321      | Manage Wishlist                  | Medium   | André       | 100%  |
| US322      | Have Product Recommendations     | Low      |             | 0%    |
| US323      | Use Account Credits              | Low      |             | 0%    |
| US324      | Manage Multiple Payment Methods  | Low      |             | 0%    |
| US325      | Appeal for Unblock               | Low      |             | 0%    |
| US326      | Report Review                    | Low      |             | 0%    |
| US327      | Preordering Games                | Low      |             | 0%    |
| US401      | Administer User Accounts         | High     | Afonso      | 100%  |
| US402      | Administrator Accounts           | Medium   | Afonso      | 100%  |
| US403      | Block and Unblock User Accounts  | Medium   | Afonso      | 100%  |
| US404      | Delete User Accounts             | Medium   | Afonso      | 100%  |
| US405      | Add / Remove Product Listing     | Medium   | Afonso      | 100%  |
| US406      | Edit Product Information         | Medium   | Afonso      | 100%  |
| US407      | Manage Products Stock            | Medium   | Afonso      | 100%  |
| US408      | Manage Product Categories        | Medium   | Afonso      | 100%  |
| US409      | View Users’ Purchase History     | Medium   | Afonso      | 100%  |
| US410      | Manage Order Status              | Medium   | Afonso      | 100%  |
| US411      | View Sales Statistics            | Low      |             | 0%    |
| US412      | Manage Product Discounts         | Low      |             | 0%    |
| US413      | Manage Reports                   | Low      |             | 0%    |

**Table 3:** GamesNest User Stories Progress

## A10: Presentation

In this section, provide a product presentation and a video presentation of our product.

### 1. Product presentation

GamesNest is an inline markplace for digital game keys for popular platforms like Steam, Epic, etc. With focus on simplicity and security our platform offers a clean, user-friendly interface. Users can browse and extensive catalog of games, vier product details and complete their purschases with secure payment methids.

In this platform you will have access to a wishlist to track you desired games, a profile to manage on your own, full purchases history and key iventory. Advance filtering and category browsing are also avaiable at GamesNest. 

### 2. Video Presentation

Watch our product demo video to see GamesNest in action:

[![Video Presentation](uploads/ec033a04ca592cce3a141b05da6d02e8/image.png)](https://github.com/AFNeves/GamesNest/blob/main/public/videos/lbaw24105.mp4)

***
GROUP24105, 22/12/2024

* Afonso Neves, up202108884@up.pt (Editor)
* André Pinto, up202108856@up.pt
* Beatriz Oliveira, up202204353@up.pt
* Victor Velasco, up202401431@up.pt
