# 📘1. Architecture & Data 
---

## 🖥️1.1 Deployment Diagram
 ### A) Web Client

The Web Client represents the end users who interact with the system through a standard web browser. All communication is established over HTTPS, ensuring data confidentiality and integrity during transmission. From this interface, users are able to browse the catalog, search for books, view promotional offers, and place orders directly on the platform.

### B) Admin Actor

The Admin Actor is responsible for managing catalog data, users, and promotional offers within the platform. Administrators connect through HTTPS to guarantee secure communication, and their operations are routed to the same web server as regular users but with privileged access to specialized administration modules.

### C) Web Server (Django)

The Web Server is the core of the system, implemented with the Django framework, which manages the business logic. It contains several deployment components, including the Book Catalog that manages the storage, retrieval, and display of books; the Offers Module that handles the creation and visualization of promotions; the Login and Sessions component that manages authentication and secure access; and the AI Recommendation System that connects with an external microservice to generate personalized book suggestions. The Web Server serves as the intermediary between the client, the admin, the database, and the AI microservice, ensuring smooth integration across all parts of the system.

### D) Database Server (PostgreSQL)

The Database Server stores all persistent system information using PostgreSQL. Its relational schema includes tables for Books (title, author, category, price, availability), Users (accounts, credentials, roles), and Offers (discounts with start and end dates). This server is connected to the Web Server through a secure internal network, which prevents unauthorized external access and ensures data confidentiality and reliability.

### E) AI Microservice

The AI Microservice is an external component accessed through an API. It provides personalized book recommendations via a RESTful service, extending the platform’s functionality by integrating machine learning or external algorithms without overloading the core application. This modular approach allows scalability and flexibility for future enhancements in the recommendation system.

### F) Communication and Security

## All external interactions, such as those between the Web Client and Web Server or between the Admin and Web Server, are conducted over HTTPS to guarantee confidentiality and data integrity. The secure internal network ensures protected communication between the Web Server and the Database Server, while the API connection with the AI Microservice is also secured to maintain reliability and integrity of the exchanged data.
---
<img width="780" height="463" alt="image (1)" src="https://github.com/user-attachments/assets/41ac3d67-3d31-4e91-8e6c-d510776a1ee3" />

---

## 🧩1.2 Component Diagram

### A) Admin Panel – Django Admin

The Admin Panel, implemented with Django Admin, is used by administrators to perform CRUD operations on books, stock, and orders. It provides privileged access to manage the platform’s core resources and communicates directly with the backend to validate and update the data stored in the system.

### B) Frontend Web – Django Templates

The Frontend Web is built with Django Templates and represents the user interface of the system. Through this interface, users can search for books, view details, manage their shopping cart, and interact with the chatbot. The frontend relies on backend APIs to present dynamic and updated information.

### C) Backend – Django 5 & Django REST Framework

The Backend, developed with Django 5 and the Django REST Framework, contains the main business logic of the platform. It manages user authentication and permissions through Django Auth and provides several APIs, such as Orders for cart and purchase management, Catalog for accessing books and categories, Ratings for reviews and evaluations, and the AI Chatbot Service, which offers personalized recommendations.

### D) Database – PostgreSQL 16


The Database Server, implemented in PostgreSQL 16, stores all persistent system information. It includes relational tables such as Users, which hold credentials and roles; Books, which contain metadata like title, author, and availability; Orders, which record purchases and cart data; and Ratings, which store user reviews. The backend communicates with this database to ensure data consistency and reliability.


---
<img width="833" height="742" alt="image (2)" src="https://github.com/user-attachments/assets/95018523-62d9-422a-8b95-4dccc718eb20" />

---


## 🗂️ 1.3 Data Model

### A) User

The User entity stores the essential information of each client, such as ID, name, username, password, address, phone number, and email. It also contains methods to log in, log out, purchase books, and edit personal information. Each user can be associated with multiple shopping carts and orders, which reflect their interactions within the platform.

### B) Admin

The Admin entity represents the administrators responsible for managing the system. It includes attributes like ID, name, username, and password, as well as methods to add, edit, or delete books. Through this entity, the catalog is kept up to date and relevant for users.

### C) Books

The Books entity manages the catalog information, including author, format, description, genre, image, ISBN, number of pages, rating, price, and stock. It allows retrieving book details through its method book_info(). Books are associated with shopping carts, orders, and administrators who update their records.

### D) ShoppingCart

The ShoppingCart entity stores temporary selections made by a user. It includes attributes such as cart ID, user ID, books added, and total price. It has methods to add or remove books, calculate the total, and proceed to checkout. Each user may have one or more shopping carts, depending on their activity.

### E)Order

The Order entity represents confirmed purchases. It stores the order ID, user ID, list of books, order date, total price, and status. Its method update_status() allows changing the order’s state (e.g., pending, completed, canceled). Orders are linked to users and contain multiple books from the catalog.

### F) BookRecommender

The BookRecommender entity manages personalized recommendations for each user. It stores the recommender ID, user ID, recommended books, and the recommendation strategy used. Its methods include generating, setting strategies, retrieving, and clearing recommendations. This entity allows the system to provide intelligent suggestions based on user preferences.
---
![WhatsApp Image 2025-10-17 at 5 35 38 PM](https://github.com/user-attachments/assets/877e9c7c-6e53-4141-82e0-7e71c39b0995)

---
# 🎨 2. Mockups

These mockups provide an initial visualization of how the Acentos platform will support its core functionalities. They illustrate the processes of book searching, catalog browsing, promotions display, and user authentication, while also emphasizing responsive design, simplicity, and consistency to ensure an intuitive and accessible experience for all users.

---
### A) Catalog View

The Catalog View mockup displays the list of books available in the store. Featured titles are shown with their price, genre, and a “see more” button to access detailed information. On the right panel, users can search by title, author, or genre and apply filters to refine results. This design facilitates book discovery and simplifies the navigation process.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/f1a5d518-b73b-4ee2-98de-73e29b5db25c" />

### B) Promotions Page

The Promotions Page highlights special offers such as “2x1 on selected books” or “15% discount for students.” It also showcases thematic collections and best sellers, encouraging customers to explore new titles while benefiting from discounts. The interface includes filtering options on the side, maintaining consistency across the platform.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/52fa8424-05b0-417b-aad9-4c56ae9fe55f" />


### C) Login Page

The Login Page provides a simple and secure interface for user authentication. It includes fields for entering username and password, ensuring quick access to personal# ized services such as order history and recommendations. Filters and search functions remain visible, preserving the browsing experience even while accessing the login form.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/91b5f18c-8b59-44e5-b0dc-7d0b644ab63a" />

---

# 🎥3. Video

The video presents the team introduction, the problem addressed, and the proposed solution supported by system diagrams. It also includes the user stories selected for Sprint 2, a demonstration of the functional prototype, and the next steps for future development.

*Link*: https://youtu.be/_j1qfI3zTgc?si=mMqFM-AXdiLQGWSb

---
