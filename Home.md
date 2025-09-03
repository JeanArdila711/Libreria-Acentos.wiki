# 📘 1. Introduction
The Introduction section provides an overview of the Requirements Specifications and the scope of the system. The introduction section is divided into 4 subsections. A general introduction should not be provided, only subsections should be developed.

---

## 🎯 1.1. Purpose

The purpose of the Nexus platform is to provide an intelligent, modern web solution for the independent bookstore Acentos, which currently lacks an online presence. The system aims to increase visibility, expand the customer base, and facilitate access to the catalog for both local and external audiences.

By integrating features such as an AI-powered book recommendation engine (planned for future implementation via API) and an intuitive web interface, Nexus will deliver a seamless experience for discovering books, accessing promotions, and placing in-store pickup orders. This initiative supports the bookstore’s business sustainability, particularly within its surrounding academic community, and strengthens its competitive position against larger online retailers.



---

## 📦 1.2. Scope

### A) Software Product Identification
Nexus is a web-based intelligent platform developed for the independent bookstore Acentos. It will be implemented using Django as the main framework and PostgreSQL as the database management system.

### B) Functions
The system will offer an online book catalog populated with an external inventory, provide search and filtering capabilities, display promotions, and allow users to create accounts. Registered users will be able to place in-store pickup requests and receive a digital ticket as confirmation. A future update will integrate an AI-powered recommendation engine through an API connection.

### C) Application, Benefits, Objectives, and Goals
The application will enhance the bookstore’s visibility and accessibility to both EAFIT University students and the general public. Benefits include broader market reach, increased sales potential, improved customer engagement, and a more personalized browsing experience. The main objectives are to modernize the bookstore’s services, strengthen its presence in both physical and digital markets, and leverage technology to remain competitive.

### D) Consistency with Higher-Level Specifications
This scope aligns with the overarching system objectives of improving the bookstore’s digital presence, fostering customer loyalty, and supporting the sustainable growth of the business.

---

## 🧩 1.3. Product Overview
   
### 🔎 1.3.1. Product Perspective::

Nexus is a standalone web application designed to serve as the digital extension of the Acentos bookstore. While it operates independently, it is intended to integrate with external services — notably an API-based AI recommendation engine in future iterations — and to be compatible with modern web browsers and standard internet infrastructure.

A) **System Interfaces::**  
   - External API interface for AI-based recommendations *(planned for future implementation)*.  
   - Optional integration with third-party payment systems in future updates.  

B) **User Interfaces::**  
   - Web-based graphical user interface (GUI) accessible via desktop and mobile browsers.  
   - Responsive design to ensure usability across different screen sizes.  
   - Navigation through menus, search bar, and filtering options.  

C) **Hardware Interfaces::**  
   - No specialized hardware required beyond standard user devices (desktop, laptop, tablet, smartphone) with internet connectivity.  
   - Server hosting with sufficient CPU and RAM to handle concurrent user requests and database queries.  

D) **Software Interfaces::**  
   - Django web framework for back-end development.  
   - PostgreSQL database for catalog and user data storage.  
   - HTML, CSS, and JavaScript for front-end rendering.  
   - RESTful APIs for future AI recommendation integration.  

E) **Communications Interfaces::**  
   - HTTP/HTTPS protocols for secure client–server communication.  

F) **Memory::**  
   - Server memory capacity sufficient to store the external book catalog, user accounts, and order records.  
   - Database indexing to optimize search queries and reduce memory usage during operations.  

G) **Operations::**  
   - Continuous operation with scheduled maintenance periods.  
   - Administrative access for managing the catalog, promotions, and user accounts.  

H) **Site Adaptation Requirements::**  
   - Hosting environment capable of running Django with PostgreSQL support.  
   - Adaptable configuration for deployment in both development and production environments.  


---

### ⚙️ 1.3.2. Product functions

1. **User Registration and Authentication**  
   - Allow new users to create accounts with basic personal information and email verification.  
   - Authenticate returning users with secure login credentials.  
   - Support account management, including password reset and profile updates.  

2. **Book Catalog Management**  
   - Display an online catalog sourced from an external inventory.  
   - Provide search and filtering capabilities by title, author, genre, and other attributes.  
   - Display detailed information for each book, including description, price, and availability.  

3. **Promotions and Offers**  
   - Display ongoing promotions and discounts within the catalog interface.  
   - Highlight featured books and seasonal offers.  

4. **Order Placement for In-Store Pickup**  
   - Allow authenticated users to place pickup requests for selected books.  
   - Generate and send a digital ticket as proof of the order *(future functionality)*.  

5. **Book Recommendation System** *(future functionality)*  
   - Integrate an AI-powered recommendation engine via API to suggest books based on user preferences and history.  

6. **Administrative Tools**  
   - Enable administrators to add, modify, and remove books from the catalog.  
   - Manage user accounts, promotions, and inventory updates.  



---

### 👥 1.3.3 User Characteristics

1. **General Public**
   - **Age range:** All ages, from young readers to senior customers.
   - **Educational level:** Varies widely, from high school students to academic professionals.
   - **Technical expertise:** Basic familiarity with web browsing and online shopping; the platform’s design will prioritize intuitive navigation to accommodate users with minimal technical skills.

2. **University Students and Academic Staff**
   - **Primary audience:** Mainly students from EAFIT University.
   - **Digital literacy:** Higher, accustomed to online platforms and mobile access.
   - **Reading preferences:** Likely to seek both academic and leisure materials.

3. **Accessibility Considerations**
   - Clear typography, adjustable font sizes, and responsive design will ensure usability across devices and for users with varying needs.

4. **Customer Behavior**
   - Some users may be price-sensitive and drawn to promotions or discounts.
   - Others may prefer curated or AI-driven recommendations to discover new titles.
   - A portion of users will choose the convenience of reserving online with in-store pickup to avoid shipping costs or delays.


---

### 🚧 1.3.4. Limitations

A) **Regulatory Policies:**  
   - The platform must comply with applicable Colombian e-commerce and data protection regulations (e.g., *Habeas Data Law*) regarding user privacy and personal data handling.

B) **Hardware Limitations:**  
   - No specialized hardware is required; performance depends on the hosting server’s processing power, memory, and internet bandwidth.

C) **Interfaces to Other Applications:**  
   - The AI recommendation system, when implemented, will depend on third-party APIs, which may introduce limitations such as request quotas or service downtime.

D) **Parallel Operation:**  
   - The platform will support multiple concurrent users, but excessive simultaneous access may impact performance without adequate server scaling.

E) **Audit Functions:**  
   - Activity logs will be maintained for administrative monitoring, but detailed transaction auditing will be basic in the initial release.

F) **Control Functions:**  
   - Administrative actions (e.g., catalog updates, account management) will require authentication and authorization.

G) **Signal Handshake Protocols:**  
   - Not applicable beyond standard HTTP/HTTPS request–response handling.

H) **Quality Requirements:**  
   - The platform is expected to maintain high reliability and availability, with minimal downtime outside of scheduled maintenance.

I) **Criticality of the Application:**  
   - The system is not mission-critical but is essential for maintaining the bookstore’s online presence and business continuity.

J) **Safety and Security Considerations:**  
   - All user data and transactions must be transmitted securely via HTTPS.

K) **Physical/Mental Considerations:**  
   - The interface design will prioritize ease of use, minimizing cognitive load for users of varying technical skill levels.


---

## 📚 1.4. Definitions

- **AI (Artificial Intelligence):**  
  Simulation of human intelligence processes by machines—especially computer systems—including learning, reasoning, and self-correction.

- **API (Application Programming Interface):**  
  A set of protocols and tools that allow different software systems to communicate with each other.

- **Catalog:**  
  The organized list of books available on the platform, including titles, authors, genres, and descriptions.

- **Django:**  
  An open-source, high-level Python web framework that encourages rapid development and clean, pragmatic design.

- **GUI (Graphical User Interface):**  
  A visual interface allowing users to interact with the system through graphical elements such as buttons, menus, and icons.

- **HTTP (Hypertext Transfer Protocol):**  
  The protocol used for transferring web pages on the internet.

- **HTTPS (Hypertext Transfer Protocol Secure):**  
  An extension of HTTP that uses encryption (SSL/TLS) to secure data transmitted between the user and the server.

- **In-Store Pickup:**  
  A service that allows customers to order products online and collect them physically at the store location.

- **Nexus:**  
  The name of the software platform developed for the Acentos bookstore.

- **PostgreSQL:**  
  An open-source, object-relational database management system known for its reliability and advanced features.

- **RESTful API:**  
  An API that follows the constraints of the REST (Representational State Transfer) architectural style, commonly used for web services.


***
---

# 🖥️ 2. Overall Description

## 🌐 2.1 Product Perspective

The Nexus platform is a web-based standalone application serving as the digital extension of the Acentos bookstore. It operates independently but is designed for future integration with external APIs, such as an AI-powered recommendation engine, and optional third-party payment systems. It will be fully compatible with modern browsers and standard internet infrastructure.

- **System Interfaces:**  
  - API interface for AI recommendations *(future)*.  
  - Optional payment gateway integration *(future)*.  

- **User Interfaces:**  
  - Responsive GUI accessible via desktop and mobile.  
  - Navigation via menus, search bar, and filters.  

- **Hardware Interfaces:**  
  - Standard user devices with internet connection.  
  - Server hosting with adequate CPU/RAM.  

- **Software Interfaces:**  
  - Django (backend)  
  - PostgreSQL (database)  
  - HTML/CSS/JavaScript (frontend)  
  - REST APIs for integration  

- **Communications Interfaces:**  
  - HTTP/HTTPS protocols  

- **Memory:**  
  - Sufficient storage for catalog, accounts, and orders.  
  - Indexed database for optimized queries.  

- **Operations:**  
  - Continuous operation with scheduled maintenance.  
  - Admin access for content and user management.  

- **Site Adaptation:**  
  - Hosting with Django + PostgreSQL support.  
  - Configurations for dev and production environments.

---

## ⚙️ 2.2 Product Functions

1. **User Registration & Authentication**  
   - Create accounts with verification  
   - Secure login & password reset  

2. **Book Catalog Management**  
   - Search, filter, and view book details  

3. **Promotions & Offers**  
   - Highlight discounts and featured titles  

4. **Order Placement (In-store Pickup)**  
   - Submit pickup requests  
   - Receive digital ticket *(future)*  

5. **AI Book Recommendations** *(future)*  
   - Personalized suggestions via API  

6. **Administrative Tools**  
   - Manage catalog, users, and promotions  

---

## 👥 2.3 User Classes and Characteristics

- **General Public:** All ages, basic web literacy.  
- **University Students/Staff:** Higher digital literacy, seeking academic and leisure materials.  
- **Accessibility:** Clear typography, responsive design, adjustable font sizes.  
- **Customer Behavior:** Price-sensitive users, promotion seekers, and AI-curated readers.

---

## 🚧 2.4 Operating Environment

- **Client Side:** Modern browsers (Chrome, Firefox, Edge, Safari) on desktop and mobile.  
- **Server Side:** Django + PostgreSQL running on a Linux-based hosting environment.  
- **Network:** Stable internet connection; HTTPS for all transactions.  

---

## 📉 2.5 Design and Implementation Constraints

- Compliance with Colombian e-commerce and data protection laws (*Habeas Data*).  
- Hosting must support Django and PostgreSQL.  
- Third-party API limitations (quotas, downtime).  
- Performance impact under heavy simultaneous access.

---

## 🔄 2.6 User Documentation

- Online help section  
- FAQ page  
- Step-by-step guides for common tasks (registration, ordering, searching)

---

## 📦 2.7 Assumptions and Dependencies

- External inventory data is accurate and regularly updated.  
- Future AI API will be available and stable.  
- Users have access to devices with internet connectivity.  
---
# 5. Project Management 

##  Weekly Meeting Records
###   Week 1

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Diego Eduardo Chourio García** | Set up the Django development environment and the deployment diagram. | Implement the user authentication and registration module. | Adjust SMTP mail server parameters for sending confirmations. |
| **Jerónimo Restrepo Cardona** | Designed the data model for the catalog and the database structure. | Integrate the catalog with the external inventory source. | External inventory not updated in real time. |
| **Sara Echeverri Gómez** | Developed the product vision templates and user stories. | Add the promotions section. | Adjust style compatibility in older browsers. |
| **JEAN CARLO ARDILA** | Created the domain diagram. | Improve query performance. | Slow queries when handling large volumes of data. |
| **Yessetk Rodriguez** | Created the homepage, set up navigation, and helped create the domain diagram. | Implement the order module for in-store pickup and digital ticket generation. | Missing final OpenAI API. |
| **Tomas Posada** | Defined the system requirements and technical constraints. |Align requirements with implementation of order module and API integration. | Pending validation of assumptions and dependency risks.
---

## Team Retrospective

###  What should we continue doing? (Best practices)
- Maintain constant communication within the workgroup.  
- Document progress and changes in the GitHub repository.  
- Use version control for each developed module.  
- Hold weekly meetings to align tasks and objectives.  

###  What should we start doing? (Process improvements)
- Implement automated unit tests for each module.  
- Define a clearer workflow for integrations.  
- Assign cross-code reviews before each merge.  
- Plan tasks in more detail using Kanban boards.  

###  What should we stop doing? (Process problems and bottlenecks)
- Avoid developing without confirming necessary external dependencies.  
- Stop accumulating tasks without logging them in the backlog.  
- Reduce last-minute changes to requirements without team consensus.  

---
###   Week 2

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Diego Eduardo Chourio García** | Developed and implemented the user authentication and registration module. | Connect the database with the website. | Integrating the book information into the website using the database may cause compatibility errors. |
| **Jerónimo Restrepo Cardona** | Integrated the catalog with the external inventory source. | Design the component model. | Define a uniform level of detail for the components. |
| **Sara Echeverri Gómez** | Added the promotions section. | Maintaining the Kanban, establishing the homepage, and creating the progress demo video. | Updating the Kanban correctly and consistently with the actual project progress.|
| **Jean Carlo Ardila** | Improved query performance. | Create the section introduction and develop the Relational Database Model. | Integrating the section introduction with the main code.|
| **Yessetk Rodriguez** | Delivered the order module for in-store pickup and digital ticket generation. | Implement the search filters, the promotions functionality, the catalog module, and also develop the mockups.| Managing the complexity of implementing several functionalities simultaneously.|
| **Tomas Posada Suarez** | Aligned requirements with implementation of order module and API integration. | Develop the Deployment Diagram.| Guarantee that the deployment diagram remains up-to-date and consistent with the real system architecture.|


---

## 📋 Top 10 Project Requirements

1. The system must allow user registration and login with email verification.  
2. It must have an updated book catalog, filterable by category, author, and price.  
3. The catalog must integrate with the external inventory source.  
4. It must allow adding books to a shopping cart.  
5. Implement an order module with an in-store pickup option.  
6. Generate a digital ticket for each purchase made.  
7. Display promotions and discounts in a featured section.  
8. The design must be responsive and adaptable to mobile devices.  
9. It must include a search bar with advanced filters.  
10. All information must be stored in a secure PostgreSQL database.  

---

