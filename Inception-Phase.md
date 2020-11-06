Obj Oriented Anal/Des Group Project P1 - Inception Phase Case Study 1: City of Windsor Group #16

Christopher Falkner 
Shane Tracey 
Hunter Denomme

You are to assist the City of Windsor in developing the next generation open data access portal, complete with the ability to collect data, manage it, distribute it in various formats, and deliver high-quality API libraries for developers. Your mission, inspired by what other tools you have seen in these case studies, to present to the stakeholders in the City a state of the art tool for open data.
Project Phase 1:​ INCEPTION - Draw from the City's website any information you need (such as vision, open data plan, etc.) to create a document for inception, addressing all 9 inception artifacts. Be creative and realistic in the features of the open data management tool that you are going to create. ​DUE: October 19, 11:59pm

Vision and business case​ ​ -Chris
High level goals and constraints
The main goal for this project is to align our development with the Vision statement that the City represents. The application must give quality and potential, to further advance our healthy environment where people have a strong sense of belonging. To achieve this we must create a reliable and intuitive system so that's easily accessible to all Windsor’s citizens.

Use-Case model​ ​ ​-Chris
Functional requirements (10% in details)
The most important use case to fulfill would be making the data more accessible and simple to use. With its current state being that you have to download the various data files to view them, converting them to all be viewed directly on the website would be a major enhancement. Alongside that, creating a more intuitive category system so that people can find the services easier. At the moment the search options are limited, increasing the options can help users locate the information quicker.

Supplementary specification​ ​-Shane
Key and mostly non-functional requirements with impact on the architecture
Language for the project to be written in. The city of Windsor could have a preference of coding language dependent upon the knowledge of their IT personnel. The physical appearance of the portal to the end user. Whether the appearance is bare with just text and fields for querying data sets or a more visually appealing portal that includes images and possibly videos.
       
Glossary​ ​ -Shane
Domain terminology and data dictionary
Open data -​ ​data​ that anyone can access, use and share. Governments, businesses and individuals can use ​open data​ to bring about social, economic and environmental benefits.
API - a set of functions and procedures allowing the creation of applications that access the features or data of an operating system, application, or other service. 
VBA(Visual Basic for Applications) - is an implementation of Microsoft's event-driven programming language Visual Basic 6, which was declared legacy in 2008, and is an associated integrated development environment
Accessible - able to be easily obtained or used.
Opportunity cost - ​the loss of potential gain from other alternatives when one alternative is chosen.
IT(information technology) - the study or use of systems (especially computers and telecommunications) for storing, retrieving, and sending information.
Maintenance (Program) - ​is the process of modifying a software or program after delivery to achieve any of these outcomes − Correct errors. Improve performance.
SQL (Structured Query Language) - lets you access and manipulate databases.

Risk List and Management Plan​ ​ ​-Shane
Describe risks (business, technical, resource, schedule)
There aren't too many risks in tackling the challenge of enhancing the public’s experience using the City of Windsor’s open data sets. Schedule wise, there isn’t an immediate demand for the portal. Since this project wouldn’t be for a typical client, a business, rather the government, the time of delivery isn’t affecting profits. The only concern in regards to schedule would be the inability to accurately produce an end date.
since we aren’t the most familiar with the topic of the project. Some technical issues could be slow processing times resulting from excess traffic to the portal. This portal is available for all windsorites and anyone else, making the potential amount of traffic quite great. This reality would also give rise to the risk of high maintenance. Some business decisions have to be made prior to discussing the risks that can be associated with the projects. For example, to be compensated by a flat rate or with some sort of variable rate including total hours working on the portal. If our group came to a decision to be compensated with a flat rate, we could be losing a lot of money in opportunity cost if the project exceeds the timeframe we give ourselves to come up with the finished product.
   
Prototypes and proof of concepts​ Clarify vision, validate technical ideas - Chris (minus pictures of the prototype)
Link on the City Website
On the City’s webpage, they have a fairly empty area that just contains the link to the open data resource page. By giving it the name “Open Data Portal” and creating a button, it fills more of the space up and gives more of an idea where the user will be heading. Clicking the portal button will bring users to our open data site.
Open Data Portal: Main Webpage
This main page displays a clear and simple interface for the user to be greeted when opening to this site. The old website had text above and all data just below it. With this layout, the user can more efficiently search for what they need either through the bar or the most popular categories at the top.


Iteration Plan​  -​Chris
What to do in the first elaboration phase
For the first elaboration phase, we must
first convert the documents into a form
so that it can be viewed directly on the web. Depending on how development goes, getting at least a preview of what the document entails would be a great starting point. Once that can get done, our next major goal should be figuring out how we can rearrange the data so that it's easier to find. We can take inspiration from other cities' open data websites (Toronto, London) to help guide our vision.

Phase Plan and software development plan​  -​Hunter
Tools, people, education, and other resources
In this phase we need to assemble the team that will make our goals achievable. With the goal to make all of the data searchable, we will need to find someone who is able to convert all of our data into a database and program that database to work seamlessly with a search box for our users to use. For our other goal of making all of the data viewable from within the website. First we will need to find an API that is able to tell the differences between different file types. From looking at the cities websites they have many different file types for different data (.cvs, .kmv, .dwg, ex). Now this would need to be done on the server side using something like PEAR. Once that is done you would also need to use something like VBA from microsoft to be able to generate an image of the data.

Development Case​  -Hunter 
Customization of UP steps and artifacts for the project
Use case: The user enters the webpage. They are greeted by an array of categories and a search bar. The user can either search through the categories for their files or use the search bar. If the database is made with SQL we will need to make sure to have all the security measures in place like sql injections protections. Depending on how much data is being stored and all the different types of files. We will need to look at the best searching algorithms.