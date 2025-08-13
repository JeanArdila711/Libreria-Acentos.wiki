# ⚙️ 3.1  Functional Requirements
---
The FRs define the key functions that will ensure the platform achieves its goal: selling books efficiently and securely. These are the actions users will be able to perform (register, search, filter, purchase) and that administrators will be able to manage (add books, update stock, view orders). Without these functions, the system would not fulfill its purpose.
---
- **FR01 – User Registration**
The system shall allow account creation with full name, valid email, and password to enable access to personalized features.

- **FR02 – Unique Email Validation**
The system shall ensure that no duplicate email addresses are registered, preventing multiple accounts with the same email.

- **FR03 – Login**
The system shall allow users to log in using a valid email and password to access their account features.

- **FR04 – Password Recovery**
The system shall provide secure password recovery via a link sent to the registered email.

- **FR05 – Search by Title**
The system shall allow users to search for books by title from the search interface.

- **FR06 – Filter by Category/Genre**
The system shall allow filtering the book list by selected category or genre.

- **FR07 – Book Detail Page**
The system shall display a complete book detail view including title, author(s), genre, year, synopsis, price, availability, and average rating.

- **FR08 – Add Book to Cart**
The system shall allow users to add books to a shopping cart.

- **FR09 – Modify Cart Quantity**
The system shall allow changes to the quantity of any book in the cart.

- **FR10 – Automatic Total Calculation**
The system shall automatically update the cart total in real time when quantities change or items are removed.

- **FR11 – Remove Book from Cart**
The system shall allow removal of books from the shopping cart.

- **FR12 – Payment via Secure Gateway**
The system shall process payments through a security-compliant payment gateway.

- **FR13 – Purchase Confirmation Email**
The system shall send a purchase receipt with order details to the user’s email after successful payment.

- **FR14 – Add Books by Administrator**
The system shall allow administrators to register new books with title, author, category, price, stock, and synopsis.

- **FR15 – Edit Books by Administrator**
The system shall allow administrators to modify existing book information.

- **FR16 – Remove Books by Administrator**
The system shall allow administrators to remove books from the catalog.

- **FR17 – Personalized Recommendations**
The system shall display at least three personalized book recommendations based on purchase history or ratings.

- **FR18 – Reviews and Ratings**
The system shall allow registered users to post one text review and a rating (1–5) per book.

- **FR19 – Purchase History**
The system shall display each user’s order history including date, status, and amount.

- **FR20 – Help and Recommendation Chatbot**
The system shall include a chatbot that answers at least 20 predefined FAQs and provides book recommendations on request.

# 🎯 3.2 Usability Requirements (UR)
The URs ensure that everything already in the system is easy and pleasant to use. They are meant to make sure that anyone, even first-time visitors, can find a book, add it to the cart, and complete the purchase without getting lost. They also ensure that the design is fast, clear, and works equally well on both mobile devices and desktop computers.
---
- **UR01 – Easy Task Completion**
At least 80% of new users should be able to complete main actions (like searching, adding items to the cart, or simulating a purchase) in less than 5 minutes without help.

- **UR02 – Fast Loading**
The homepage and product catalog should load in under 3 seconds on a normal internet connection.

- **UR03 – Works on Any Device**
The design must look and work well on screens of all sizes, from mobile phones to desktop monitors.

- **UR04 – Easy to Read**
The interface should have good contrast and clear text so it’s easy for everyone to read.

- **UR05 – Helpful Error Messages**
Error messages should clearly explain the problem and tell users how to fix it.

# 🗄️ 3.3 Database Requirements (DBR)
In this project, the DBRs set the rules to make sure information is always well-organized, protected, and available. This includes ensuring that each user, book, and order has a unique identifier, that information is kept secure (especially passwords and payment data), and that relationships between data remain consistent so the catalog, purchase history, and chatbot always display correct information.
---
- **DBR01 – Unique Identifiers**
Each main entity (User, Book, Order, Review) shall have a unique primary key.

- **DBR02 – Secure Credential Storage**
Passwords shall be stored using salted one-way hashing.

- **DBR03 – Referential Integrity**
The database shall maintain referential integrity between related entities.

- **DBR04 – Orders with Status**
Orders shall include user ID, date, status, and total amount.

- **DBR05 – Chatbot Conversation History**
The database shall store chatbot conversation logs for 12 months unless deletion is requested.

# ⛔ 3.4 Constraints (CR)
The CRs are fixed conditions that cannot be changed and that guide the development. In this project, they include using Django with Python 3.12, working with PostgreSQL, complying with data protection laws, and ensuring compatibility with key browsers. They also cover security and performance standards, such as having the chatbot respond quickly and making sure payments are processed securely.
---
- **CR01 – Technology Stack**
The system shall be developed in Django (Python 3.12).

- **CR02 – Browser Compatibility**
The application shall be compatible with current Chrome and Firefox versions on desktop and mobile.

- **CR03 – Payment Gateway Compliance**
The payment gateway shall meet applicable security standards such as PCI DSS.

- **CR04 – Data Protection**
Personal data handling shall comply with Law 1581 of 2012 and related regulations.

- **CR05 – Chatbot Latency**
The chatbot shall respond to 95% of requests in under 2 seconds under normal load.