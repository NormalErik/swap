Before commencing design with a design method, you need to think about what you are doing and why [^1]. We categorize these “what” and “why” questions as architectural drivers [^1]. These drivers include a design purpose, quality attributes, primary functionality, architectural concerns, and constraints [^1]. These considerations are critical to the success of the system and, as such, they drive and shape the architecture [^1].
## Design Purpose
You need to be clear about the purpose of the design that you want to achieve, because this has impact on the design itself. The purpose includes things like, when and why but also the business goals of the organization.

**Project proposal** as architecture design purpose would be one example. It is not uncommon that, as part of determining project feasibility, schedule, and budget, an initial architecture is created. Such an architecture would not be very detailed; its purpose is to understand and break down the architecture in sufficient detail that the units of work are understood and hence may be estimated.

**Exploratory Prototype** would be another option. In this case, the purpose of the architecture design process is not so much to create a releasable or reusable system, but rather to explore the domain, to explore new technology, to place something executable in front of a customer to elicit rapid feedback, or to explore some quality attribute (such as performance scalability or failover for availability).

**Architecture during development** would be a third option. This could be for an entire new system, for a substantial portion of a new system, or for a portion of an existing system that is being refactored or replaced. In this case, the purpose is to do enough design work to satisfy requirements, guide system construction and work assignments, and prepare for an eventual release.

The purposes varies for greenfield systems in mature domains, for greenfield systems in novel domains, and for brownfield system. 

In a **mature domain** the architect can reuse existing systems as examples and confidently make estimates based on analogy. 

In **novel domains** processes will be far more complex and risky, and may have highly variable results. In these circumstances, a prototype of the system, or a key part of the system, may need to be created to mitigate risk and reduce uncertainty. In many cases, this architecture may also need to be quickly adapted as new requirements are learned and embraced. 

In **brownfield systems**, while the requirements are better understood, the existing system is itself a complex object requirements are better understood, the existing system is itself a complex object that must be well understood for planning to be accurate.

Finally, the development organization’s goals during development or maintenance may affect the architecture design process. For example, the organization might be interested in designing for reuse, designing for future extension or subsetting, designing for scalability, designing for continuous delivery, designing to best utilize existing project capabilities and team member skills, and so forth. Or the organization might have a strategic relationship with a vendor. Or the CIO might have a specific like or dislike and wants to impose it on your project.
## Quality Attributes

> Quality attributes are defined as being measurable or testable properties of a system that are used to indicate how well the system satisfies the needs of its stakeholders. Because quality tends to be a subjective concept in itself, these properties allow quality to be expressed succinctly and objectively.

The best way to discuss, document, and prioritize quality requirements is a set of scenarios., which is practically describes the system's response to some stimulus. You can use the following template to write them down:

| No  | Entry            | Explanation                                                                 |
| --- | ---------------- | --------------------------------------------------------------------------- |
| 1.  | Stimulus source  | Origin of stimulus (person(role), system, etc.)                             |
| 2.  | Stimulus         | Type of stimulus (specific event)                                           |
| 3.  | Artifact         | What (part) needs to react to the stimulus (whole system, certain function) |
| 4.  | Environment      | Context factors that influence the fulfillment of the requirements          |
| 5.  | Response         | Type of response                                                            |
| 6.  | Response Measure | Measurement as foundation for determining whether quality is fulfilled      |
An example for the quality characteristic "Availability" could be:

| No  | Entry            | Explanation                                                                                                                                                |
| --- | ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1.  | Stimulus source  | (network connection) DB-server                                                                                                                             |
| 2.  | Stimulus         | A DB-server is no longer reachable / does not reply                                                                                                        |
| 3.  | Artifact         | Persistent data                                                                                                                                            |
| 4.  | Environment      | Normal operation                                                                                                                                           |
| 5.  | Response         | The error is identified and logged, remaining servers are used. Recovery of relevant customer data from backups is initiated.                              |
| 6.  | Response Measure | Customers who did not have their data stored on this server are not impacted, other customers experience an interruption of availability of max 5 minutes. |

As with other requirements, scenarios should be prioritized. This can be achieved by considering two dimensions that are associated with each scenario and that are assigned a rank of importance: 
- The first dimension corresponds to the importance of the scenario with respect to the success of the system. This is ranked by the customer. 
- The second dimension corresponds to the degree of technical risk associated with the scenario. This is ranked by the architect. 

The following table shows quality attribute scenarios from a Network Management System by Kazman and Cervantes.[^3]

| ID   | Quality Attribute      | Scenario | Associated use case | Priority |
|------|------------------------|----------|---------------------|----------|
| QA-1 | Performance | Several network devices send traps to the management system at peak load. 100% of the traps are successfully processed and stored. | Detect network device fault (UC-2) | H, H |
| QA-2 | Modifiability | A new network device management protocol is introduced to the system as part of an update. The protocol is added successfully without any changes to the core components of the system. | Configure network device (UC-5) | M, M |
| QA-3 | Availability | A failure occurs in the management system during operation. The management system resumes operation in less than 30 seconds. | All | H, H |
| QA-4 | Performance | The management system collects performance data from a network device during peak load. The management system collects all performance data within 5 minutes to ensure no loss of data. | Collect performance data (UC-7) | H, H |
| QA-5 | Performance, Usability | A user displays the event history of a particular network device during normal operation. The list of events from the last 24 hours is displayed within 1 second. | Display Event history (UC-3) | H, M |
| QA-6 | Security | A user performs a change in the system during normal operation. It is possible to know who performed the operation and when it was performed 100% of the time. | All | H, M |
## Primary Functionality

When designing an architecture, you need to consider at least the primary functionality. Primary functionality is usually defined as functionality that is critical to achieve the business goals that motivate the development of the system. Other criteria for primary functionality might be that it implies a high level of technical difficulty or that it requires the interaction of many architectural elements. As a rule of thumb, approximately 10 percent of your use cases or user stories are likely to be primary.

You need to think how functionality will be allocated to elements (usually modules) to promote modifiability or reusability, and also to plan work assignments.

The primary functionality shall be visualized with the help of a use-case diagram. Additionally the user-stories should follow the classic template: `As a [type of user/role], i want to [action or capability], so that [benefit or outcome]`.

The following use-case diagram shows use-cases from a Network Management System by Kazman and Cervantes.

```mermaid

usecase-beta
direction LR

actor Time
actor Technician
actor Administrator
actor Device("Network device")

systemBoundary "Network Management System"
    UC1("UC-1: Monitor network status")
    UC2("UC-2: Detect fault")
    UC3("UC-3: Display event history")
    UC4("UC-4: Manage network device")
    UC5("UC-5: Configure network device")
    UC6("UC-6: Restore configuration")
    UC7("UC-7: Collect performance data")
    UC8("UC-8: Display information")
    UC9("UC-9: Visualize performance data")
    UC10("UC-10: Log in")
    UC11("UC-11: Manage users")
end

%% Time
Time -- UC2
Time -- UC7

%% Technician
Technician -- UC1
Technician -- UC3
Technician -- UC8
Technician -- UC9
Technician -- UC10

%% Administrator
Administrator --|> Technician
Administrator -- UC4
Administrator -- UC5
Administrator -- UC6
Administrator -- UC11

%% Network device
UC2 -- Device
UC4 -- Device
UC5 -- Device
UC6 -- Device
UC7 -- Device

```

## Architectural Concerns

### General concerns
These are “broad” issues that one deals with in creating the architecture, such as establishing an overall system structure, the allocation of functionality to modules, the allocation of modules to teams, organization of the code base, startup and shutdown, and supporting delivery, deployment, and updates.
### Specific concerns
These are more detailed system-internal issues such as exception management, dependency management, configuration, logging, authentication, authorization, caching, and so forth that are common across large numbers of applications. Some specific concerns are addressed in reference architectures (see Section 2.5.1), but others will be unique to your system. Specific concerns also result from previous design decisions. For example, you may need to address session management if you previously decided to use a reference architecture for the development of web applications. 
### Internal requirements
These requirements are usually not specified explicitly in traditional requirement documents, as customers usually seldom express them. Internal requirements may address aspects that facilitate development, deployment, operation, or maintenance of the system. They are sometimes called “derived requirements”.
### Issues
These result from analysis activities, such as a design review (see Section 8.6), so they may not be present initially. For instance, an architectural evaluation may uncover a risk that requires some changes to be performed in the current design.

## Constraints
A constraint is a decision over which you have little or no control as an architect. The job is to design the best system that is possible, despite the constraints you face. Sometimes you might be able to argue for loosening a constraint, but in most cases you have no choice but to design around the constraints.
### Technical constraints
- Use only open source technology
- Technology needs to allow commercial use
- mandated technologies
- other systems with which your system needs to interoperate or integrate
### Non-technical constraint
- laws and standards that must be complied with
- the abilities and availability of your developers
- deadlines that are non-negotiable

The following table shows constraints from a Network Management System by Kazman and Cervantes.[^3]

| ID     | Constraint |
|--------|------------|
| CON-1  | A minimum of 50 simultaneous users must be supported. |
| CON-2  | User workstations use the following operating systems: Windows, OSX, and Linux. |
| CON-3  | An existing relational database server must be used. |
| CON-4  | Network connection between users workstations and the server is unreliable. |
| CON-5  | Future support for mobile clients. |
| CON-6  | A minimum of 600 time servers must be supported (Initial deployment 100 time servers, 100 more / year during 5 years). |
| CON-7  | Each time server sends, on average, 10 traps/hour. |
| CON-8  | Performance data needs to be collected in intervals of no more than 5 minutes as higher intervals result in time servers discarding data. |
| CON-9  | Events from the last 30 days must be stored. |
| CON-10 | The development team is familiar with Java technologies. |

---

[^1]: https://repo.darmajaya.ac.id/3948/1/Designing%20Software%20Architectures_%20A%20Practical%20Approach%20%28%20PDFDrive%20%29.pdf

[^2]: https://iso25000.com/index.php/en/iso-25000-standards/iso-25010

[^3]: https://www.youtube.com/watch?v=d_gRoI3oHag
