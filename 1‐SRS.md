# Table of Contents  
1. [Introduction](#Introduction)  
1. [Actors/Roles](#Actors/Roles)  
1. [Context Diagram](#Context-Diagram)
1. [Use Case](#Use-Case)  
1. [Use-Case Specification](#Use-Case-Specification)  
1. [Functional Requirements](#Functional-Requirements)
1. [Quality Attributes](#Quality-Attributes)
1. [Constraints](#Constraints)
1. [Assumptions](#Assumptions)

 
# Introduction
Online bookstores have revolutionized the way we buy books. Gone are the days of scouring physical stores for that specific title or waiting weeks for a special order to arrive. Today, we can do this with a few clicks, we can browse millions of books, from the latest bestsellers to rare finds, and have them delivered to his doorstep in a matter of days.

# Actors/Roles
* Buyer: A person who intends to purchase books from the e-book store.
* Publisher: Entities responsible for publishing books available on the website.

# Context Diagram 
![context](https://github.com/Hashem-Alyasari/E-Book-Store/assets/163287003/51419a7f-c332-4ac9-bd76-57ce6e154e0d)



# Use Case 

![Untitled Diagram drawio](https://github.com/Hashem-Alyasari/E-Book-Store/assets/163287106/14f679eb-285d-4a00-ae70-2b707462b0bd)


# Use Case Specification

## Create Account

| ID                | 1                                           |
|-------------------|---------------------------------------------|
| **Brief description** | The user can create a new account on the website. |
| **Primary Actors** | User                                       |
| **Secondary Actor** | None                                      |
| **Preconditions**  | None                                       |
| **Main Flow**      | 1. The use case starts when the user clicks on "Create account".<br>2. The user enters their details (e.g., name, email, password).<br>3. The system validates the input details.<br>4. The system creates a new account for the user.<br>5. The system sends a confirmation email to the user. |
| **Postconditions** | 1. The user receives a confirmation email.<br>2. The user account is created and stored in the system. |
| **Alternative flows** | 1. If the email is already in use, the system notifies the user and prompts for a different email. |

## Login

| ID                | 2                                           |
|-------------------|---------------------------------------------|
| **Brief description** | The user can log into their account.    |
| **Primary Actors** | User                                       |
| **Secondary Actor** | None                                      |
| **Preconditions**  | The user must have an existing account.    |
| **Main Flow**      | 1. The use case starts when the user clicks on "Login".<br>2. The user enters their email and password.<br>3. The system validates the email and password.<br>4. If valid, the user is logged into their account. |
| **Postconditions** | 1. The user is logged into the system.     |
| **Alternative flows** | 1. If the email or password is incorrect, the system notifies the user. |

## Search for a Book

| ID                | 3                                           |
|-------------------|---------------------------------------------|
| **Brief description** | The user can search for books in the system. |
| **Primary Actors** | User                                       |
| **Secondary Actor** | None                                      |
| **Preconditions**  | None                                       |
| **Main Flow**      | 1. The use case starts when the user enters a search query.<br>2. The system searches for books matching the query.<br>3. The system displays the search results to the user. |
| **Postconditions** | 1. The user sees a list of books matching their search query. |
| **Alternative flows** | 1. If no books are found, the system notifies the user. |

##  Order a Book

| ID                | 4                                           |
|-------------------|---------------------------------------------|
| **Brief description** | The user can order a book.              |
| **Primary Actors** | User                                       |
| **Secondary Actor** | None                                      |
| **Preconditions**  | The user must be logged in.                |
| **Main Flow**      | 1. The use case starts when the user selects a book to order.<br>2. The book is added to the cart.<br>3. The user proceeds to checkout.<br>4. The user confirms the order and makes payment.<br>5. The system processes the payment and confirms the order. |
| **Postconditions** | 1. The user receives an order confirmation.<br>2. The order is recorded in the system. |
| **Alternative flows** | 1. If payment fails, the system notifies the user. |

##  Checkout

| ID                | 5                                           |
|-------------------|---------------------------------------------|
| **Brief description** | The user can checkout their cart.       |
| **Primary Actors** | User                                       |
| **Secondary Actor** | None                                      |
| **Preconditions**  | The user must be logged in and have items in their cart. |
| **Main Flow**      | 1. The use case starts when the user proceeds to checkout.<br>2. The user reviews their order.<br>3. The user provides payment information.<br>4. The system processes the payment.<br>5. The system confirms the order and generates a receipt. |
| **Postconditions** | 1. The user receives an order confirmation and receipt.<br>2. The order is processed and prepared for shipment. |
| **Alternative flows** | 1. If payment fails, the system notifies the user. |

## Upload a Book

| ID                | 6                                           |
|-------------------|---------------------------------------------|
| **Brief description** | The publisher can upload a book to the system. |
| **Primary Actors** | Publisher                                  |
| **Secondary Actor** | None                                      |
| **Preconditions**  | The publisher must be logged in.           |
| **Main Flow**      | 1. The use case starts when the publisher clicks on "Upload a book".<br>2. The publisher enters book details and uploads the book file.<br>3. The system validates the book details and file.<br>4. The system saves the book in the system. |
| **Postconditions** | 1. The book is available in the system for users to find and order. |
| **Alternative flows** | 1. If the book details or file are invalid, the system notifies the publisher. |


# Functional Requirements

1. The website shall display detailed information about each book, including title, author, genre, and synopsis.
1. The website shall display the author's information, including biography and other published works.
1. Users shall be able to create an account to manage their purchases and preferences.
1. Users shall have the ability to place orders for selected books.
1. Users shall be provided with order tracking functionality to monitor the status and delivery of their orders.
1.  Publishers shall have the capability to upload and manage their books on the platform.

# Quality Attributes

1. The system shall maintain 24/7 availability to ensure uninterrupted access for users across different time zones.

1. The system shall employ robust security measures to safeguard users' personal information, payment details, and transactional data.
1. The system shall prioritize user-friendliness through intuitive interfaces, clear navigation, and helpful prompts to enhance the overall shopping experience.

# Constraints

1. The project will follow the waterfall development approach, ensuring a systematic and structured approach to software development.
1. The project development timeline will be fixed, with clearly defined phases, including requirements gathering, design, implementation, testing, deployment, and maintenance.

# Assumptions
1. Users are expected to have access to a compatible device (e.g., desktop, laptop, smartphone, tablet) with internet connectivity to browse and purchase books from the e-book store.
1. Users are assumed to create an account on the platform to access personalized features and services offered by the e-book store.
1. The e-book store will primarily focus on digital book sales, with options for physical copies available through partnerships with distribution channels.




