##  Weekly Meeting Records

##  Week 1

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Diego Eduardo Chourio García** | Set up the Django development environment and the deployment diagram. | Implement the user registration and login module (FR01, FR03). | Adjust SMTP mail server parameters for email confirmations. |
| **Jerónimo Restrepo Cardona** | Designed the data model for the catalog and the database structure. | Integrate the book catalog with database and implement search by title (FR05). | Defining optimal database indexes for search performance. |
| **Sara Echeverri Gómez** | Developed the product vision templates and user stories. | Design the homepage with responsive layout and navigation. | Adjust style compatibility in older browsers. |
| **JEAN CARLO ARDILA** | Created the domain diagram and data model. | Implement unique email validation (FR02) and secure password hashing (DBR02). | Handling concurrent registration requests safely. |
| **Yessetk Rodriguez** | Created the homepage, set up navigation, and helped create the domain diagram. | Implement the shopping cart module (FR08, FR09, FR10, FR11). | Managing cart state persistence across sessions. |
| **Tomas Posada** | Defined the system requirements and technical constraints. | Align requirements with implementation and validate functional requirements compliance. | Pending validation of assumptions and dependency risks. |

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
| **Diego Eduardo Chourio García** | Implemented user registration and login module (FR01, FR03). | Implement password recovery functionality (FR04) and email verification system. | Testing email delivery in different email providers. |
| **Jerónimo Restrepo Cardona** | Integrated catalog with database and implemented search by title (FR05). | Implement filter by category/genre (FR06) and optimize search queries. | Handling multiple simultaneous filter criteria efficiently. |
| **Sara Echeverri Gómez** | Designed homepage with responsive layout and navigation. | Create book detail page layout (FR07) and implement responsive design adjustments. | Maintaining consistent design across all screen sizes. |
| **Jean Carlo Ardila** | Implemented unique email validation (FR02) and password hashing (DBR02). | Design and implement the PostgreSQL database schema with referential integrity (DBR03). | Ensuring optimal database normalization and performance. |
| **Yessetk Rodriguez** | Implemented shopping cart module (FR08, FR09, FR10, FR11). | Develop automatic total calculation in real-time and cart persistence logic. | Synchronizing cart state between frontend and backend. |
| **Tomas Posada Suarez** | Aligned requirements with implementation and validated FR compliance. | Create the deployment diagram and document system architecture decisions. | Keeping architecture documentation synchronized with implementation. |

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

---

## Week 3

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Diego Eduardo Chourio García** | Implemented password recovery (FR04) and email verification system. | Complete user profile management and test authentication flows end-to-end. | Handling edge cases in password recovery token expiration. |
| **Jerónimo Restrepo Cardona** | Implemented filter by category/genre (FR06) and optimized search queries. | Develop book detail page functionality (FR07) including all book information display. | Loading related book data efficiently without performance impact. |
| **Sara Echeverri Gómez** | Created book detail page layout (FR07) and responsive design adjustments. | Design and implement the shopping cart UI with real-time updates. | Synchronizing UI updates with backend cart modifications. |
| **Jean Carlo Ardila** | Designed and implemented PostgreSQL schema with referential integrity (DBR03). | Implement database backup procedures and create admin user roles. | Configuring automated backup schedules without impacting performance. |
| **Yessetk Rodriguez** | Developed automatic total calculation and cart persistence logic. | Begin implementing payment gateway integration (FR12) research and setup. | Understanding payment gateway API requirements and compliance. |
| **Tomas Posada Suarez** | Created deployment diagram and documented architecture decisions. | Review system architecture and prepare component diagram documentation. | Ensuring all architectural decisions are properly documented. |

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

## Week 4

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Diego Eduardo Chourio García** | Completed user profile management and tested authentication flows. | Implement purchase confirmation email system (FR13) and test email templates. | Ensuring email templates render correctly across email clients. |
| **Jerónimo Restrepo Cardona** | Developed book detail page functionality (FR07) with complete information display. | Implement administrator book management: add, edit, remove books (FR14, FR15, FR16). | Designing intuitive admin interface for book management. |
| **Sara Echeverri Gómez** | Designed and implemented shopping cart UI with real-time updates. | Create administrator dashboard layout and admin panel interface design. | Balancing functionality with usability in admin interface. |
| **Jean Carlo Ardila** | Implemented database backup procedures and created admin user roles. | Develop purchase history functionality (FR19) and order status tracking. | Efficiently querying large order history datasets. |
| **Yessetk Rodriguez** | Researched and set up payment gateway integration (FR12). | Complete payment gateway integration and implement secure payment flow. | Testing payment flows in sandbox environment thoroughly. |
| **Tomas Posada Suarez** | Reviewed system architecture and prepared component diagram documentation. | Finalize all architecture documentation and create system constraints document. | Coordinating documentation with ongoing development changes. |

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

## Week 5

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Jerónimo Restrepo Cardona** | Implemented administrator book management (FR14, FR15, FR16). | Develop book reviews and ratings system (FR18) including validation and display. | Preventing spam reviews and ensuring data integrity. |
| **Sara Echeverri Gómez** | Created administrator dashboard layout and admin panel interface. | Design review and rating UI components and implement responsive layout. | Displaying ratings in an intuitive and attractive way. |
| **Jean Carlo Ardila** | Developed purchase history functionality (FR19) and order status tracking. | Implement order management system with status updates (DBR04). | Managing complex order state transitions correctly. |
| **Yessetk Rodriguez** | Completed payment gateway integration and secure payment flow. | Implement personalized book recommendations system (FR17) using purchase history. | Developing efficient recommendation algorithm with limited data. |

---

## Team Retrospective

### What should we continue doing? (Best practices)
- Maintain CI/CD pipeline with automatic tests on each commit.
- Continue mandatory code review by at least 2 team members.
- Keep documentation as code within the repository.
- Sustain velocity metrics tracking and burndown charts.

### What should we start doing? (Process improvements)
- Implement definition of done checklist for each task.
- Schedule regular demo preparation sessions.
- Consolidate project documentation incrementally.
- Begin preparing lessons learned document.

### What should we stop doing? (Process problems and bottlenecks)
- Avoid adding new features without proper testing.
- Stop underestimating time required for documentation tasks.
- Reduce context switching between multiple complex tasks.

---

## Week 6

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Jerónimo Restrepo Cardona** | Developed book reviews and ratings system (FR18). | Implement chatbot FAQ system (FR20) with at least 20 predefined questions. | Structuring chatbot responses for natural conversation flow. |
| **Sara Echeverri Gómez** | Designed review and rating UI components with responsive layout. | Create chatbot interface design and implement chat window UI. | Ensuring chatbot UI is accessible and user-friendly. |
| **Jean Carlo Ardila** | Implemented order management system with status updates (DBR04). | Develop chatbot conversation history storage (DBR05) with 12-month retention. | Optimizing storage for high-volume conversation logs. |
| **Yessetk Rodriguez** | Implemented personalized recommendations system (FR17). | Integrate chatbot recommendation feature with existing recommendation engine. | Ensuring chatbot recommendations meet 2-second response time (CR05). |

---

## Team Retrospective

### What should we continue doing? (Best practices)
- Maintain high code quality standards with automated testing.
- Continue regular documentation updates.
- Keep sprint velocity consistent and predictable.
- Sustain proactive communication about blockers.

### What should we start doing? (Process improvements)
- Begin user acceptance testing preparations.
- Document system administration procedures.
- Create deployment runbooks for production.
- Schedule performance benchmarking sessions.

### What should we stop doing? (Process problems and bottlenecks)
- Avoid scope creep in remaining weeks.
- Stop deferring non-functional requirements.
- Reduce technical debt accumulation.

---

## Week 7

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Jerónimo Restrepo Cardona** | Implemented chatbot FAQ system (FR20) with predefined questions. | Optimize database queries and implement proper indexing for performance. | Identifying bottleneck queries under load. |
| **Sara Echeverri Gómez** | Created chatbot interface design and chat window UI. | Conduct comprehensive UI/UX testing and fix design inconsistencies. | Coordinating feedback from multiple user testing sessions. |
| **Jean Carlo Ardila** | Developed chatbot conversation storage (DBR05) with retention policy. | Implement logging and error monitoring system for production. | Configuring logging without impacting system performance. |
| **Yessetk Rodriguez** | Integrated chatbot recommendations with recommendation engine. | Optimize chatbot response time to meet CR05 requirement (under 2 seconds). | Balancing recommendation quality with response speed. |

---

## Team Retrospective

### What should we continue doing? (Best practices)
- Maintain focus on deliverables and milestones.
- Continue thorough testing before deployments.
- Keep stakeholders informed of progress.
- Sustain code documentation standards.

### What should we start doing? (Process improvements)
- Begin production environment setup and configuration.
- Create user training materials and guides.
- Document known issues and workarounds.
- Schedule load testing sessions.

### What should we stop doing? (Process problems and bottlenecks)
- Avoid over-engineering solutions.
- Stop delaying integration testing.
- Reduce dependencies on external services testing.

---

## Week 8

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Jerónimo Restrepo Cardona** | Optimized database queries and implemented proper indexing. | Implement data protection compliance measures (CR04) and privacy controls. | Understanding and implementing Law 1581 of 2012 requirements. |
| **Sara Echeverri Gómez** | Conducted UI/UX testing and fixed design inconsistencies. | Ensure browser compatibility (CR02) for Chrome and Firefox on desktop/mobile. | Testing across multiple browser versions and devices. |
| **Jean Carlo Ardila** | Implemented logging and error monitoring system. | Develop admin analytics dashboard with key metrics and reports. | Aggregating meaningful metrics from large datasets. |
| **Yessetk Rodriguez** | Optimized chatbot response time to meet CR05 requirement. | Implement helpful error messages (UR05) across all user-facing features. | Crafting clear error messages for all edge cases. |

---

## Team Retrospective

### What should we continue doing? (Best practices)
- Maintain rigorous testing protocols.
- Continue regular progress demonstrations.
- Keep technical documentation current.
- Sustain collaborative problem-solving approach.

### What should we start doing? (Process improvements)
- Begin final integration testing phase.
- Create production deployment checklist.
- Document post-deployment monitoring procedures.
- Schedule user acceptance testing with stakeholders.

### What should we stop doing? (Process problems and bottlenecks)
- Avoid introducing new features this late.
- Stop ignoring minor bugs in backlog.
- Reduce time spent on non-critical optimizations.

---

## Week 9

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Jerónimo Restrepo Cardona** | Implemented data protection compliance (CR04) and privacy controls. | Ensure homepage and catalog load under 3 seconds (UR02) through optimization. | Identifying and eliminating performance bottlenecks. |
| **Sara Echeverri Gómez** | Ensured browser compatibility (CR02) for Chrome and Firefox. | Ensure readable interface with good contrast (UR04) and accessibility improvements. | Meeting WCAG accessibility standards comprehensively. |
| **Jean Carlo Ardila** | Developed admin analytics dashboard with metrics and reports. | Implement payment gateway PCI DSS compliance measures (CR03). | Understanding and implementing complex security standards. |
| **Yessetk Rodriguez** | Implemented helpful error messages (UR05) across features. | Conduct end-to-end testing to ensure 80% task completion in under 5 minutes (UR01). | Creating realistic user testing scenarios. |

---

## Team Retrospective

### What should we continue doing? (Best practices)
- Maintain focus on bug fixing and stabilization.
- Continue thorough regression testing.
- Keep deployment documentation updated.
- Sustain clear communication channels.

### What should we start doing? (Process improvements)
- Begin production environment hardening.
- Create incident response procedures.
- Document rollback procedures.
- Schedule final security review.

### What should we stop doing? (Process problems and bottlenecks)
- Avoid any non-essential feature additions.
- Stop postponing bug fixes.
- Reduce time in meetings, focus on execution.

---

## Week 10

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Jerónimo Restrepo Cardona** | Optimized homepage and catalog loading time (UR02). | Conduct comprehensive system security audit and vulnerability assessment. | Identifying and fixing security vulnerabilities systematically. |
| **Sara Echeverri Gómez** | Ensured readable interface (UR04) and accessibility improvements. | Finalize all responsive design adjustments and cross-device testing. | Ensuring consistent experience across all device types. |
| **Jean Carlo Ardila** | Implemented payment gateway PCI DSS compliance (CR03). | Create comprehensive system documentation and API documentation. | Documenting complex system interactions clearly. |
| **Yessetk Rodriguez** | Conducted end-to-end testing for task completion time (UR01). | Implement automated testing suite for critical user flows. | Achieving adequate test coverage for all scenarios. |

---

## Team Retrospective

### What should we continue doing? (Best practices)
- Maintain strict quality control measures.
- Continue comprehensive documentation efforts.
- Keep focus on system stability.
- Sustain proactive issue resolution.

### What should we start doing? (Process improvements)
- Begin final production deployment preparations.
- Create go-live checklist and timeline.
- Document lessons learned throughout project.
- Schedule post-launch monitoring strategy meeting.

### What should we stop doing? (Process problems and bottlenecks)
- Avoid any code changes without thorough testing.
- Stop working on features, focus on polish.
- Reduce unnecessary meetings and distractions.

---

## Week 11

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Jerónimo Restrepo Cardona** | Conducted comprehensive security audit and vulnerability assessment. | Perform load testing to ensure system handles expected user volume. | Simulating realistic production load conditions. |
| **Sara Echeverri Gómez** | Finalized responsive design and cross-device testing. | Create user documentation, help guides, and FAQ pages. | Writing clear documentation for non-technical users. |
| **Jean Carlo Ardila** | Created comprehensive system and API documentation. | Implement final monitoring and alerting configurations. | Configuring meaningful alerts without false positives. |
| **Yessetk Rodriguez** | Implemented automated testing suite for critical flows. | Conduct final functional requirements verification (FR01-FR20). | Ensuring all requirements are fully implemented and tested. |

---

## Team Retrospective

### What should we continue doing? (Best practices)
- Maintain zero-bug policy for critical issues.
- Continue detailed test coverage.
- Keep all stakeholders informed.
- Sustain disciplined release management.

### What should we start doing? (Process improvements)
- Begin production deployment dry runs.
- Create production monitoring dashboard.
- Document all configuration changes.
- Schedule final stakeholder demo.

### What should we stop doing? (Process problems and bottlenecks)
- Avoid any risky changes at this stage.
- Stop adding to documentation backlog.
- Reduce parallel work streams, focus serially.

---

## Week 12

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Jerónimo Restrepo Cardona** | Performed load testing and verified system capacity. | Execute production database migration and verify data integrity. | Ensuring zero data loss during migration process. |
| **Sara Echeverri Gómez** | Created user documentation, help guides, and FAQ pages. | Finalize all training materials and create quick reference guides. | Ensuring documentation covers all user scenarios. |
| **Jean Carlo Ardila** | Implemented final monitoring and alerting configurations. | Conduct final constraint verification (CR01-CR05) and compliance check. | Verifying all technical constraints are met. |
| **Yessetk Rodriguez** | Conducted final functional requirements verification (FR01-FR20). | Conduct final usability requirements testing (UR01-UR05). | Meeting all usability benchmarks under realistic conditions. |

---

## Team Retrospective

### What should we continue doing? (Best practices)
- Maintain rigorous change control process.
- Continue daily standup meetings for coordination.
- Keep risk register updated.
- Sustain clear escalation procedures.

### What should we start doing? (Process improvements)
- Begin final production deployment countdown.
- Create launch day coordination plan.
- Document known issues for launch.
- Schedule post-launch retrospective.

### What should we stop doing? (Process problems and bottlenecks)
- Avoid any non-critical changes.
- Stop all feature work completely.
- Reduce stress, maintain team morale.

---

## Week 13

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Jerónimo Restrepo Cardona** | Executed production database migration and verified integrity. | Perform final production environment setup and pre-launch verification. | Coordinating final production configurations. |
| **Sara Echeverri Gómez** | Finalized training materials and quick reference guides. | Prepare launch communications and user onboarding materials. | Coordinating launch messaging timing. |
| **Jean Carlo Ardila** | Conducted constraint verification (CR01-CR05) and compliance check. | Execute production deployment and monitor system stability. | Ensuring smooth deployment with zero critical issues. |
| **Yessetk Rodriguez** | Conducted usability requirements testing (UR01-UR05). | Monitor initial user activity and collect early feedback. | Responding quickly to initial user issues. |

---

## Team Retrospective

### What should we continue doing? (Best practices)
- Maintain excellent team coordination.
- Continue 24/7 monitoring during launch.
- Keep stakeholders continuously updated.
- Sustain rapid issue response capability.

### What should we start doing? (Process improvements)
- Begin transition to maintenance mode.
- Create long-term roadmap planning.
- Document launch day timeline and results.
- Schedule comprehensive post-mortem.

### What should we stop doing? (Process problems and bottlenecks)
- Avoid panic during launch issues.
- Stop second-guessing prepared procedures.
- Reduce unnecessary communications overhead.

---

## Week 14

| **Student** | **What did you do last week?** | **What will you do this week?** | **Obstacles?** |
|-------------|--------------------------------|----------------------------------|----------------|
| **Jerónimo Restrepo Cardona** | Performed production deployment and pre-launch verification. | Monitor system performance and address any post-launch issues. | Responding to unexpected production issues promptly. |
| **Sara Echeverri Gómez** | Prepared launch communications and onboarding materials. | Analyze user feedback and create post-launch satisfaction report. | Gathering meaningful feedback from diverse users. |
| **Jean Carlo Ardila** | Executed production deployment and monitored stability. | Conduct post-launch system analysis and create technical report. | Identifying areas for future optimization. |
| **Yessetk Rodriguez** | Monitored initial user activity and collected feedback. | Analyze user engagement metrics and document feature adoption rates. | Interpreting early usage patterns meaningfully. |

---

## Team Retrospective

### What should we continue doing? (Best practices)
- Maintain proactive system monitoring.
- Continue responsive user support.
- Keep documentation updated with production learnings.
- Sustain team collaboration and knowledge sharing.

### What should we start doing? (Process improvements)
- Begin planning for future iterations and enhancements.
- Create maintenance and support schedule.
- Document technical debt for future sprints.
- Schedule regular performance review meetings.

### What should we stop doing? (Process problems and bottlenecks)
- Avoid rushing into new features without analysis.
- Stop crisis mode mentality, transition to steady state.
- Reduce launch stress, celebrate team success.

---