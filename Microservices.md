Microservices are highly valuable for large softwares but if compared with monolithic applications they sometimes require hardware, network, software, operations, other tools & resources which exceed almost 6 times than those for traditional monolithic applications.

INTRO

Microservices are like tiny building blocks which are independent, autonomous, feature specific, small, separate and have their own DEVELOPMENT, BUILDING, INTEGRATION, TESTING, DEPLOYMENT and even OPERATIONAL process for each service (though not recommended).

MICRO-SERVICES OR MONO APPS ?

Generally teams first go with traditional monolithic applications and then when it gets stable they try to convert it into smaller business feature specific services (This approach has its own pros and cons).

Its highly difficult, complex and error prone to convert a monolithic software into microservices. But having microservices from start is also confusing as to decide domains, services, scope, DevOps pipeline, data storage schema and UI components at start when requirements are not clear or full is a daunting task in itself.

Therefore, many teams prefer monolithic softwares first and then go to micro services architecture once software is stable.

THINGS TO LOOK FOR A NEW MICRO-SERVICE

1. Service Name
2. Reason for that Service Creation
3. Programming Language(s) to be used
4. Programming Paradigms
5. Libraries, Frameworks of those Programming Languages
6. Its Architecture
7. Communication Protocols
8. Communication Data Format (With other services)
9. Integration Patterns
10. Database Patterns
11. Authentication and Authorization
12. Domains for that Service
13. Database Schema
14. CI Pipeline
15. DevOps Tools
16. DevOps Strategy
17. Release Mechanism
18. 3rd Party Dependencies
19. Monitoring Mechanism
20. Logging Mechanism
21. Testing Types Required
22. Maintenance Process
23. Resolution Management Process
24. Backup Process and Mechanism
25. Restore Process and Mechanism
26. Configuration Management
27. Failure Resolution
28. Deployment Plans and Deployment Patterns
29. Integration Tests
30. Acceptance Criteria
31. Performance Criteria
32. Non Functional Requirements
33. A look at Scalability and Resiliency
34. Canary or Blue Green Deployment
35. Development Workflow Process
36. Test Workflow Process
37. Environments (TEST, QA, IV&V, BETA...)
38. Source Code Repository
39. API Documentation
40. Service Discovery
41. Containers or Virtual Images
42. Incident Response Mechanism
43. Change Management
44. Problem Management
45. Modules or Components (Within that Single Service)
46. Data Reporting or Data Warehousing if any
47. Development Platform
48. Operational Costs
49. Front Ends (UI Components or Micro Frontends)
50. Security implementation Mechanism

IMAGE CREDIT & SOURCE
https://lnkd.in/gKK9RfA
https://lnkd.in/dzEP8seW

![Microservices](https://media-exp1.licdn.com/dms/image/C4D22AQGOIp-pIkRsMg/feedshare-shrink_1280/0/1641428094153?e=1644451200&v=beta&t=PJsg3FKj28e_peEqKRY8rPpQjkFQc7-sYOEG4CzK88I)

Example Of A Microservices System

One typical example of a microservice ecosystem is point of sale system that is used by every major retailers of any type and scale. They have standard features offered by any software such as ordering items, purchasing or calculating tax and inventory on any item based upon specific rules, laws, workflows, use cases, deals and promotions

1. ORDER SERVICE
2. TAX SERVICE
3. PRICE SERVICE
4. LOCATION SERVICE
5. QUOTE SERVICE
6. PAYMENT SERVICE
7. TAX SERVICE
8. INVENTORY SERVICE
9. VENDOR SERVICE
10. CUSTOMER SERVICE
11. EMPLOYEE SERVICE
12. INTEGRATING SERVICE
13. DETAILS SERVICE
14. SUPPLIER SERVICE
15. PROMOTIONS SERVICE
16. DEALS SERVICE
17. CATALOG SERVICE
18. RULES SERVICE
19. COMPLIANCE SERVICE
20. OTHER SERVICE(S)

Above is just a very high level example of a microservice. It has its own pros and cons along with standards, processes, methodologies. There are also different design patterns regarding databases, integration, ui, front-end, security, cross cutting concerns and migrations from legacy systems.

FEATURES OF MICRO-SERVICES

1. Componentization improves Scalability
2. Logical Functional Boundaries and Enhanced Resilience
3. Improved Return on Investment
4. Faster, Nimble, Flexible Ecosystem
5. Polyglot Programming
6. Separate DevOps pipeline
7. Domain Driven Design
8. Feature Based Services
9. Ease of Development
10. Communication (Asynchronous or Synchronous)
11. Separate Micro Services, Separate Teams and their separate DevOps tools
12. Autonomous Deployment Paths
13. Dozens of Architectural Styles of Microservices
14. Separate DBMS for separate Microservices
15. More Resilient than Monolithic Apps
16. More Scalable then Monolithic Apps
17. Easier to have Micro Frontends (On UI)

CHALLENGES OF MICRO-SERVICES

1. Versioning Issues
2. Dependency Issues
3. Network Issues
4. Speed Challenges
5. Performance Challenges
6. Testing Complexities
7. Monitoring Complications
8. Central Logging Issues
9. Tracing Complications
10. Rollback Difficulties
11. Security Problems
12. Debugging issues
13. Different DevOps pipelines
14. Teams Work in Silos
15. Data Consistency issues
16. Data Management
17. Overall Technical complexity
18. More Resources required
19. Governance Problems
20. Dependencies Problems

Many of the challenges can be mitigated (not fixed completely) but microservices are generally easy to develop and deploy but difficult to maintain, operate, test and debug because of their inherit complications due to distributed services

FINAL THOUGHTS

It not careful chosen microservices can become havoc and force many organizations to revert to modular monolithic systems due to complications.

IMAGE CREDIT
https://lnkd.in/dyGnbc46

![Example Of A Microservices System](https://media-exp1.licdn.com/dms/image/C4D22AQHVav6Ol7SZVw/feedshare-shrink_2048_1536/0/1641241655269?e=1644451200&v=beta&t=qRIhmX2p6KvdnNByeZq3Iplh7aQhz8iXnr2nT_cuUCc)

Microservices Book
Microservices are highly useful distributed, enterprise software system that is applicable in almost any business industry or economic sector of today's economy. They represent many flavors with different advantages, disadvantages and features specific to individual services and to microservices as a collective software platform.

Microservices architecture has different types of design patterns based upon a product / software's requirements, business usage and others. If microservices are not carefully designed, built or tested then they can result in different issues, complexities in testing, debugging, observability and governance and can be 5-7 times more complicated then an average monolith application of same business features.

FACTORS THAT EFFECT MICRO-SERVICES

1. Deploy a service
2. Inter service communication
3. Testing microservices
4. Managing transactions
5. External API communication
6. Transactions
7. Rollbacks & Reverts
8. Distributed Systems
9. Database (Shared or Per Service)
10. Event driven communication
11. Replication
12. Interoperability
13. Decomposition
14. Migration Patterns
15. Monolithic to Microservices

There are close to 30 different design patterns for microservices. But along with many benefits a software gets more complicated if its components are built using microservices. It gets really complex to deal with the following issues team have in microservices architecture

THINGS TO CONSIDER

Microservices are highly useful in dividing your application into smaller services each dealing with a specific business feature. But they are highly complicated to manage, test, deploy, observe, monitor and trace changes, user experience, actions and transactions. Similarly, they are also complicated to deal with data concurrency, consistency issues due to multiple databases and multiple UI components (micro-frontends) applied within the ecosystem.

1. Distributed Transactions
2. Logging
3. Monitoring
4. Standardization
5. Security
6. Performance
7. Data Concurrency
8. Debugging
9. Testing
10. Rollback
11. Versioning
12. Maintenance
13. Development
14. Debugging
15. Governance
16. Organization
17. Management

An excellent book for microservices patterns which is a must read for enterprise architects, microservices experts, software developers, software engineers working on microservices architecture.

FINAL NOTES

Its estimated that same monolith if converted into microservices can give many benefits of scalability, efficiency of development and use of new technologies. But on the flip side microservices can be 7-8 times more complicated

BOOK LINK (DESIGN PATTERNS)
https://lnkd.in/eBTfbsC

IMAGE CREDIT & SOUCE
https://lnkd.in/dyGnbc46
![Microservices](https://media-exp1.licdn.com/dms/image/C4D22AQHt9qeG5i5DAQ/feedshare-shrink_1280/0/1641226755370?e=1644451200&v=beta&t=zORHSQPKvmVBnF5wpiLQC24eOcXYx0SbCvr-w2Lhchs)