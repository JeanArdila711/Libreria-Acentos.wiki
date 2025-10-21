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

<html>
<body>
<!--StartFragment--><h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">Weekly Meeting Records - Week 3</h2>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Student | What did you do last week? | What will you do this week? | Obstacles?
-- | -- | -- | --
Diego Eduardo Chourio García | Implemented the user authentication and registration module. | Complete PostgreSQL database integration with the website and implement user profile management system. | Compatibility issues when integrating book information into the website using the database.
Jerónimo Restrepo Cardona | Integrated the catalog with the external inventory source. | Finalize the system component model and optimize catalog queries for better response times. | Defining a uniform level of detail for all components.
Sara Echeverri Gómez | Added the promotions section. | Update and maintain the Kanban board, consolidate the homepage with all navigation elements, and produce the progress demo video. | Keeping the Kanban board updated correctly and consistently with actual project progress.
Jean Carlo Ardila | Improved query performance. | Develop the system introduction documentation, complete the relational database model, and review code with identified technical debt. | Integrating the introduction section with the main codebase.
Yessetk Rodriguez | Delivered the order module for in-store pickup and digital ticket generation. | Implement search filters in the catalog (high priority) and develop mockups of main interfaces. | Managing the complexity of implementing several functionalities simultaneously.
Tomas Posada Suarez | Aligned requirements with implementation of order module and API integration. | Develop the complete deployment diagram and create a shared architectural decisions document. | Ensuring the deployment diagram remains up-to-date and reflects the real system architecture.

</pre>
<hr class="border-border-300 my-2">
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">Team Retrospective</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">What should we continue doing? (Best practices)</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">Maintain CI/CD pipeline with automatic tests on each commit.</li>
<li class="whitespace-normal break-words">Continue mandatory code review by at least 2 team members.</li>
<li class="whitespace-normal break-words">Keep documentation as code within the repository.</li>
<li class="whitespace-normal break-words">Sustain velocity metrics tracking and burndown charts.</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">What should we start doing? (Process improvements)</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">Implement definition of done checklist for each task.</li>
<li class="whitespace-normal break-words">Schedule final demo preparation and rehearsal sessions.</li>
<li class="whitespace-normal break-words">Consolidate all project documentation for final delivery.</li>
<li class="whitespace-normal break-words">Prepare post-project lessons learned document.</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">What should we stop doing? (Process problems and bottlenecks)</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">Avoid adding new features without proper testing.</li>
<li class="whitespace-normal break-words">Stop underestimating time required for documentation tasks.</li>
<li class="whitespace-normal break-words">Reduce context switching between multiple complex tasks.</li>
</ul>
<hr class="border-border-300 my-2">
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5">📊 Project Progress Summary (Weeks 1-5)</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">Completed Modules:</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">✅ User authentication and registration</li>
<li class="whitespace-normal break-words">✅ Product catalog with filters and search</li>
<li class="whitespace-normal break-words">✅ Promotions system</li>
<li class="whitespace-normal break-words">✅ Order module with in-store pickup</li>
<li class="whitespace-normal break-words">✅ Shopping cart and wishlist</li>
<li class="whitespace-normal break-words">✅ Reviews and ratings system</li>
<li class="whitespace-normal break-words">✅ Admin dashboard</li>
<li class="whitespace-normal break-words">✅ OpenAI integration for recommendations</li>
<li class="whitespace-normal break-words">✅ Payment system</li>
<li class="whitespace-normal break-words">✅ Notifications and transactional emails</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">Documentation Deliverables:</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">✅ Product vision and user stories</li>
<li class="whitespace-normal break-words">✅ Domain, component, and deployment diagrams</li>
<li class="whitespace-normal break-words">✅ Relational database model</li>
<li class="whitespace-normal break-words">✅ Technical API documentation</li>
<li class="whitespace-normal break-words">✅ Interface mockups</li>
<li class="whitespace-normal break-words">✅ Progress demo video</li>
<li class="whitespace-normal break-words">✅ Stakeholder presentation</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5">Quality Metrics:</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">Test coverage target: &gt;70%</li>
<li class="whitespace-normal break-words">Technical debt progressively reduced</li>
<li class="whitespace-normal break-words">Performance: page load time &lt;2s</li>
<li class="whitespace-normal break-words">Availability: &gt;99% uptime</li>
<li class="whitespace-normal break-words">Security: complete audit performed</li></ul><!--EndFragment-->
</body>
</html>
