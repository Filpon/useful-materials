# 1. Roles:
*System design interviewer* is a technical professional who leads an interview or discussion to obtain information about system architecture design for candidates for technical positions, software developers, architects or engineers. The main functions of the interviewer may include:
- Task setting. Proposing a specific task, such as designing a system, creating an API for a web application, or designing an architecture for a distributed system.
- Preparation and voice of questions. Develop a list of issues related to system design to assess the ability to create a scalable, reliable and efficient architecture.
- Evaluation of answers. Analysis of the information obtained to understand the level of knowledge and experience of the participants, as well as their approach to solving technical problems. It can be carried out both during the working session and after the interview.
- Documentation of results. Record key interview points, conclusions and recommendations for further use in the corporate environment.
- Approach analysis. The interviewer evaluates how the candidate approaches the task, which technologies and architectural patterns the candidate chooses, and how the candidate considers aspects such as performance, security, and scalability.
- Feedback. Provide feedback on their responses and, if necessary, recommendations for improvement.
The interviewer can be either an internal employee (such as a hiring manager or a technical leader) or an external expert, depending on the context of the session.

*Vacancy candidate* is a technical specialist who is interviewed for a specific technical position in the company. In the context of a technical session, the candidate may be invited to assess his skills, knowledge and compliance with the vacancy requirements. The main characteristics for assessing a candidate include:
- Qualifications. Having the necessary knowledge and experience in the field of system design.
- Preparation. The candidate usually prepares for the session by studying information about the company, its products and technologies, as well as preparing examples of their previous projects and achievements.
- Technical skills. During the session, the candidate is asked additional technical questions, tasks or tests to demonstrate skills and approaches to solving problems.
- Communication. It is important that the candidate is able to clearly and confidently explain their thoughts, approaches and decisions, as well as interact with interviewers and other participants in the session.
- Cultural compliance. Candidates are also evaluated for compliance with the company’s corporate culture and ability to work as a team.  

# 2. Stages of technical interview with recommended timing
<table>
  <tr>
    <th>Total interview time, min</th>
    <th>60</th>
    <th>90</th>
    <th>120</th>
  </tr>
  <tr>
    <td colspan="4" align="center">Introduction</td>
  </tr>
  <tr>
    <td>Time, min</td>
    <td>5</td>
    <td>10</td>
    <td>15</td>
  </tr>
  <tr>
    <td>Description</td>
    <td colspan="3">Interviewer: Greetings, presentation of yourself and the company. Explanation of the format of the session and its objectives. Candidate for the vacancy: A brief presentation of yourself, your experience and interests</td>
  </tr>
   <tr>
    <td colspan="4" align="center">Task setting</td>
  </tr>
  <tr>
    <td>Time, min</td>
    <td>5</td>
    <td>10</td>
    <td>15</td>
  </tr>
  <tr>
    <td>Description</td>
    <td colspan="3">Interviewer: Imagine you need to design system. What key components would you include in the architecture?</td>
  </tr>
  <tr>
    <td colspan="4" align="center">Functional requirements collecting</td>
  </tr>
  <tr>
    <td>Time, min</td>
    <td>5</td>
    <td>10</td>
    <td>15</td>
  </tr>
  <tr>
    <td>Description</td>
    <td colspan="3">Vacancy candidate: "Is is desktop or mobile version or universal? What opportunities does the system provide to the user? Who are users of system? Is role model exists? Is the system fully designed, or only a part of it? Are there any limitations to the system? Will everything be discussed in the interview? Prioritization of claims”</td>
  </tr>
  <tr>
    <td colspan="4" align="center">Non-functional requirements collecting</td>
  </tr>
  <tr>
    <td>Time, min</td>
    <td>5</td>
    <td>10</td>
    <td>10</td>
  </tr>
  <tr>
    <td>Description</td>
    <td colspan="3">Job Candidate - Is there an SLA agreement based on SLOs/SLIs for the client? List the metrics, if necessary, calculate: DAU/MAU<br>Number of users now, in a year, in 5 years, in 10 years<br>Number of user transactions per day<br>RPS, network traffic and number of connections<br>CPU<br>HDD/SSD<br>cost<br>traffic -Could there be traffic spikes?<br>Should architecture provide minimal development and support costs?
"</td>
  </tr>
  <tr>
    <td colspan="4" align="center">High-level design of components</td>
  </tr>
  <tr>
    <td>Time, min</td>
    <td>10</td>
    <td>15</td>
    <td>20</td>
  </tr>
  <tr>
    <td>Description</td>
    <td colspan="3">The process involves defining the main components of the system, their interactions, and the architectural patterns to be used. The process of defining and describing the main architectural components of the system, their interactions and interfaces, and key functional and non-functional requirements, providing a general understanding of the structure and behavior of the system without delving into the details of the implementation. Detailed design of components</td>
  </tr>
  <tr>
    <td colspan="4" align="center">Detailed design of components</td>
  </tr>
  <tr>
    <td>Time, min</td>
    <td>5</td>
    <td>10</td>
    <td>15</td>
  </tr>
  <tr>
    <td>Description</td>
    <td colspan="3">The process includes a detailed definition of the main components of the system, their interactions and architectural patterns that will be used. There is a deepening into the specification of internal structures and interactions of components, and the level provides a detailed view of the implementation and configuration of individual components, including their dependencies and interactions with external systems</td>
  </tr>
  <tr>
    <td colspan="4" align="center">Discussion of bottlenecks</td>
  </tr>
  <tr>
    <td>Time, min</td>
    <td>10</td>
    <td>10</td>
    <td>15</td>
  </tr>
  <tr>
    <td>Description</td>
    <td colspan="3">The process includes a detailed definition of the main components of the system, their interactions and architectural patterns that will be used. There is a deepening into the specification of internal structures and interactions of components, and the level provides a detailed view of the implementation and configuration of individual components, including their dependencies and interactions with external systems</td>
  </tr>
  <tr>
    <td colspan="4" align="center">Discussion of compromises and alternatives</td>
  </tr>
  <tr>
    <td>Time, min</td>
    <td>10</td>
    <td>10</td>
    <td>10</td>
  </tr>
  <tr>
    <td>Description</td>
    <td colspan="3">Analysis of different approaches to system design with an assessment of advantages and disadvantages. Interviewer: "What tradeoffs do you consider when choosing technology?" Applicant: “Using NoSQL may complicate some operations, but it’s justified for scalability"</td>
  </tr>
  <tr>
    <td colspan="4" align="center">Conclusion</td>
  </tr>
  <tr>
    <td>Time, min</td>
    <td>5</td>
    <td>5</td>
    <td>5</td>
  </tr>
  <tr>
    <td>Description</td>
    <td colspan="3">Summing up, discussing the strengths and weaknesses of the proposed solution. Possibility to ask questions about the proposed project for a vacancy candidate..</td>
  </tr>
</table>

# 3. Component library
- Domain Name System (DNS). DNS is a system that converts domain names understood by a human into IP addresses used by computers to communicate on a network. It provides easy navigation on the Internet, allowing users to use memorable names instead of numerical addresses.
- Load Balancer. A load balancer is a device or software that distributes incoming traffic between multiple servers to optimize resource utilization and increase application availability. It helps prevent overloading of individual servers and provides fault tolerance.
- Rate Limiter. A speed limiter is a mechanism that controls the number of requests or operations that can be performed by a user or system over a period of time. It protects resources from overload and ensures that resources are distributed fairly among users.
- Database. A database is an organized structure for storing, managing and retrieving data. It allows users to perform operations such as adding, updating and deleting data, and ensures the integrity and security of information.
- K/V Store (Key-Value Store). Key-value storage is a type of database in which data is stored as key-value pairs. This allows you to quickly extract key values, which makes such storages effective for caching and storing unstructured data.
- CDN (Content Delivery Network). A CDN is a distributed network of servers that enables fast delivery of content to users by placing copies of content closer to them. This reduces delays and increases the loading speed of web pages and media files.
- Message queue. A message queue is an asynchronous mechanism for exchanging data between system components that allows messages to be sent and received. This helps ensure reliability and scalability, allowing components to operate independently of each other.
- Monitoring. Process of tracking the status and performance of systems, applications and infrastructure in real time. It allows you to identify problems, analyze performance and ensure high availability of services.
- Distributed Logging. Distributed logging is a system that collects and stores event logs from various components of a distributed system. This simplifies analysis and debugging, allowing developers to track system behavior and identify problems.
- Caching. Caching is the process of temporarily storing data in quick access to speed up subsequent requests for that data. This reduces the load on the database and improves the performance of applications, allowing faster processing of user requests.

# 4. Additional Glossary
**API** - Application Programming Interface  
**SLA** - Service Level Agreement  
**SLO** - Service Level Objective  
**SLI** - Service Level Indicator  
**DAU/MAU** - Daily Active Users / Monthly Active Users
**RPS** - Requests Per Second  
**HDD/SSD** - Hard Disk Drive / Solid State Drive