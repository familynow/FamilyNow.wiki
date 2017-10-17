# **About** 

FamilyNow is a comprehensive, next-generation, case management software solution that helps government social services agencies protect children at risk. With FamilyNow, social services agencies can apply new technologies to manage caseloads and identify the right services to address each family's situation.

FamilyNow features modules for solving the problems of families in need – intake, investigation, case management, eligibility, financial management, provider management and administration – to make it easier for case workers to take action and improve outcomes. FamilyNow was built for child and adult protective services and also can be used to support community mental health and juvenile justice programs.

"In recent years, the needs of children and seniors have grown in complexity and scale, while budget constraints have made it difficult for social services workers to address those needs," said Mark Forman, global head of Public Sector at Unisys. "FamilyNow gives workers the automation and modern tools they need to manage large caseloads and improve decision-making and effectively collaborate, resulting in faster and better resolution of crisis situations and prevention of tragedies."

It includes secure mobile applications, which are easy to use across multiple devices, enabling workers to capture, submit and analyze the critical data they need to do their jobs from anywhere and at any time. The solution also provides features to address dangerous situations, such as a panic button and geo-locator that can alert authorities if the safety of a field worker is threatened.

#  **Application Architecture**

This prototype is based on a JavaScript based front end application and Java based backend set of RESTful API. Data is stored within a Oracle relational database.

    Front End Application - Angular.js and HTML5
    Front End Web Framework - Bootstrap
    Backend Programming Language - Java
    Backend RESTful API
        JSON Serialization - Jackson
        REST API Framework - Spring Data Rest
        Application Server - Wildfly
    Object to Relational Mapper - Hibernate ORM
    RDBMS - Oracle
    Deployment Platform - Microsoft Windows Server 2008 R2

# **Infrastructure Architecture**

We have utilized a hybrid cloud platform for the development of the prototype. We have chosen GitHub as the code repository and used on-premises cloud infrastructure (VMWare) for the continuous integration, test environment, monitoring. The production deployment is on AZure cloud.

The Unisys FamilyNow is hosted within AZure cloud. We have deployed the following environments:

Code Repository [GitLab private] 
Continuous Integration Environment (includes server and agents) [on-premises cloud infrastructure] 
Nexus Repository Server [on-premises cloud infrastructure] 
Application and environment monitoring server (Nagios Monitoring Engine) [on-premises cloud infrastructure] 
QA Environment [on-premises cloud infrastructure] 
Production Environment [AZure Cloud]

