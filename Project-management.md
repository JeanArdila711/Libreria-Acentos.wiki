##  Weekly Meeting Records

##  Week 1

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
##   Week 2

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Diego Eduardo Chourio García** | Created the user authentication and registration module. | Connect the database with the website. | Integrating the book information into the website using the database may cause compatibility errors. |
| **Jerónimo Restrepo Cardona** | Integrated the catalog with the external inventory source. | Design the component model. | Define a uniform level of detail for the components. |
| **Sara Echeverri Gómez** | Added the promotions section. | Maintaining the Kanban, establishing the homepage, and creating the progress demo video. | Updating the Kanban correctly and consistently with the actual project progress.|
| **Jean Carlo Ardila** | Improved query performance. | Create the section introduction and develop the Relational Database Model. | Integrating the section introduction with the main code.|
| **Yessetk Rodriguez** | Delivered the order module for in-store pickup and digital ticket generation. | Implement the search filters, the promotions functionality, the catalog module, and also develop the mockups.| Managing the complexity of implementing several functionalities simultaneously.|
| **Tomas Posada Suarez** | Aligned requirements with implementation of order module and API integration. | Develop the Deployment Diagram.| Guarantee that the deployment diagram remains up-to-date and consistent with the real system architecture.|
---

## Team Retrospective

### What should we continue doing? (Best practices)

- Continue strengthening communication among team members.
- Keep the Kanban board updated more frequently.
- Improve the delivery times of collaborative tasks.
- Maintain best practices in code development and documentation.

###  What should we start doing? (Process improvements)

- Establish regular sprint reviews to align progress with goals.
- Document architectural and design decisions in a shared space.
- Track technical debt and schedule time for refactoring.
- Conduct short knowledge-sharing sessions to strengthen team skills.

### What should we stop doing? (Process problems and bottlenecks)
- Overloading team members with simultaneous tasks instead of prioritizing.
- Skipping proper documentation when implementing new features.
- Holding long, unstructured meetings that reduce productivity.

## Weekly Meeting Records - Week 3

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Diego Eduardo Chourio García** | Implemented the user authentication and registration module. | Complete PostgreSQL database integration with the website and implement user profile management system. | Compatibility issues when integrating book information into the website using the database. |
| **Jerónimo Restrepo Cardona** | Integrated the catalog with the external inventory source. | Finalize the system component model and optimize catalog queries for better response times. | Defining a uniform level of detail for all components. |
| **Sara Echeverri Gómez** | Added the promotions section. | Update and maintain the Kanban board, consolidate the homepage with all navigation elements, and produce the progress demo video. | Keeping the Kanban board updated correctly and consistently with actual project progress. |
| **Jean Carlo Ardila** | Improved query performance. | Develop the system introduction documentation, complete the relational database model, and review code with identified technical debt. | Integrating the introduction section with the main codebase. |
| **Yessetk Rodriguez** | Delivered the order module for in-store pickup and digital ticket generation. | Implement search filters in the catalog (high priority) and develop mockups of main interfaces. | Managing the complexity of implementing several functionalities simultaneously. |
| **Tomas Posada Suarez** | Aligned requirements with implementation of order module and API integration. | Develop the complete deployment diagram and create a shared architectural decisions document. | Ensuring the deployment diagram remains up-to-date and reflects the real system architecture. |

---

## Team Retrospective

### What should we continue doing? (Best practices)
- Continue strengthening communication among team members.
- Keep the Kanban board updated more frequently.
- Improve the delivery times of collaborative tasks.
- Maintain best practices in code development and documentation.

### What should we start doing? (Process improvements)
- Establish regular sprint reviews to align progress with goals.
- Document architectural and design decisions in a shared space.
- Track technical debt and schedule time for refactoring.
- Conduct short knowledge-sharing sessions to strengthen team skills.

### What should we stop doing? (Process problems and bottlenecks)
- Overloading team members with simultaneous tasks instead of prioritizing.
- Skipping proper documentation when implementing new features.
- Holding long, unstructured meetings that reduce productivity.

---

---

## Weekly Meeting Records - Week 4

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Diego Eduardo Chourio García** | Completed PostgreSQL database integration with the website and implemented user profile management. | Implement shopping cart management system, develop wishlist functionality, and integrate frontend form validations. | Managing multiple cart states and ensuring data consistency. |
| **Jerónimo Restrepo Cardona** | Finalized the system component model and optimized catalog queries. | Implement automatic synchronization system with external inventory, create low-stock alerts for administrators, and optimize database indexes. | Handling synchronization conflicts and maintaining data integrity during updates. |
| **Sara Echeverri Gómez** | Updated Kanban board, consolidated homepage, and produced progress demo video. | Design and implement "About Us" page, create FAQ page, and develop transactional email templates. | Maintaining consistent design across multiple new pages. |
| **Jean Carlo Ardila** | Developed system introduction documentation and completed relational database model. | Implement logging and error monitoring system, create admin dashboard with key metrics, and develop sales reports and statistics. | Handling large data volumes in reports without impacting performance. |
| **Yessetk Rodriguez** | Implemented search filters in the catalog and developed main interface mockups. | Finalize catalog module with pagination, implement book reviews and ratings system, and develop related/recommended books section. | Efficiently calculating related books recommendations. |
| **Tomas Posada Suarez** | Developed complete deployment diagram and created architectural decisions document. | Complete OpenAI API integration for recommendations, implement AI-powered intelligent search system, and create technical documentation for external APIs usage. | Managing OpenAI API usage limits and costs. |

---

## Team Retrospective

### What should we continue doing? (Best practices)
- Maintain regular sprint reviews and architectural documentation.
- Keep technical debt tracking updated with clear priorities.
- Continue conducting knowledge-sharing sessions.
- Sustain cross-code reviews before merging.

### What should we start doing? (Process improvements)
- Implement centralized logging system for better debugging.
- Set up staging environment for pre-production testing.
- Document APIs using OpenAPI/Swagger format.
- Track code metrics (test coverage, cyclomatic complexity).

### What should we stop doing? (Process problems and bottlenecks)
- Avoid implementing features without proper integration planning.
- Stop postponing technical debt refactoring.
- Reduce time spent in debugging due to insufficient logging.

---

---

## Weekly Meeting Records - Week 5

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Diego Eduardo Chourio García** | Implemented shopping cart system, wishlist functionality, and frontend form validations. | Implement payment gateway (simulated or sandbox), develop order processing system, and create confirmation flow with email notifications. | Complex integration with payment gateway and handling different payment scenarios. |
| **Jerónimo Restrepo Cardona** | Implemented automatic inventory synchronization, low-stock alerts, and optimized database indexes. | Implement automatic database backup system, create disaster recovery procedures, and develop REST API for internal frontend consumption. | Backup execution time and ensuring zero data loss during recovery. |
| **Sara Echeverri Gómez** | Designed and implemented "About Us" page, FAQ page, and transactional email templates. | Create privacy policy and terms of use pages, design contact page with functional form, and prepare final project presentation for stakeholders. | Ensuring legal compliance with GDPR/data protection regulations. |
| **Jean Carlo Ardila** | Implemented logging system, admin dashboard with metrics, and sales reports. | Implement complete automated testing suite (unit + integration), configure basic CI/CD pipeline, and conduct code security audit. | Configuring CI/CD pipeline in new environment and achieving target test coverage. |
| **Yessetk Rodriguez** | Finalized catalog module with pagination, reviews system, and related books section. | Implement real-time notification system, develop user panel with order history, and create order tracking functionality. | Implementing WebSockets for real-time notifications and maintaining connection stability. |
| **Tomas Posada Suarez** | Completed OpenAI API integration for recommendations and intelligent search system. | Implement AI-based recommendation system, create customer service chatbot with OpenAI, and develop sentiment analysis for reviews. | Managing intensive OpenAI API usage costs and implementing effective caching strategies. |

---

## Team Retrospective

### What should we continue doing? (Best practices)
- Maintain CI/CD pipeline with automatic tests on each commit.
- Continue mandatory code review by at least 2 team members.
- Keep documentation as code within the repository.
- Sustain velocity metrics tracking and burndown charts.

### What should we start doing? (Process improvements)
- Implement definition of done checklist for each task.
- Schedule final demo preparation and rehearsal sessions.
- Consolidate all project documentation for final delivery.
- Prepare post-project lessons learned document.

### What should we stop doing? (Process problems and bottlenecks)
- Avoid adding new features without proper testing.
- Stop underestimating time required for documentation tasks.
- Reduce context switching between multiple complex tasks.

---