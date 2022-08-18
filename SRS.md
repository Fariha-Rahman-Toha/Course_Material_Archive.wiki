# Software Requirements Specification for Course Material Archive  <br>

**Prepared by** <br>
Khadiza Akter (2054901067) <br>
Fabiha Kabir (2054901071) <br>
Fariha Rahman Toha (2054901081)<br>
Tasfia Zaima (205901093)<br>
<br>
**Bangladesh University of Professionals**<br>
**Department of ICT (BICE-2020)**<br>
**18 August 2022**<br>
# **Revision History**<br>
<table border="1">
<tr> <th>Name</th> <th>Date</th> <th>Version</th> </tr>
<tr> <td>Fariha Rahman Toha <br> (2054901081)</td> <td>18.08.2022</td> <td>1.0</td> </tr> 
</table>
<br>
<h1><bold>1. Introduction</bold></h1><br>
Without an archive the civilization has no memory and no scope to learn from its success and failures. It is important for students to access their course materials so that they can revise the courses they have completed but have lacking and also to study materials ahead for better understandings when the lecturers teach. Also, without an archive lecturers will have to spend more money and time in printing materials which is totally unacceptable in this era of technology. Based on these problems, there came the necessity of a system to alleviate these situations and hence came the need of 'Course Material Archive' software. A course material archive is a form of an electronic archive system with the account on what it archives, which are course materials only. The track of course materials are kept by this archive. The users of this system can upload as well as download course materials depending on their roles in the system. It is a web based software which will serve as a backup to any approved course material of any course in the department and will also give student the ability of having their materials in their phones and other devices with an online connection. Design and Implementation of 'Course Material Archive' software will provide a better archiving system for institutions. <br>
<h2>1.1 Purpose</h2>
The software for Course Material Archive is developed with the view to make the learning experience of students better as well as a platform for the teachers to easily upload all lecture materials. The software will provide an online environment for course interactions. It will help in planning and delivering educational content to students, automate the process of collecting course materials and enables collaboration among students. Since a large number of students are handled by the teachers, it is not possible to keep track whether all the necessary course material reached them properly. The implementation of course material archive software will make this job easier as the time and cost will be reduced. Moreover, the student will get excess to the necessary lectures slides, questions of previous years, class notes, academic books and other necessary files under a single online web page. The smart functioning of the software helps to reduce the work loads of both students and teachers and ensure ease of excess to necessary course materials. <br>
<h2>1.2 Document Conventions</h2>
IEEE format is used to write this SRS document. Headings are bold to make the document more readable and attractive. The document is presented in A4 size page. Throughout this document the following conventions were used:<br>
<ul type='disc'><li>Times New Roman is used as font</li>
<li>Main headings are kept a size 14</li>
<li>Sub Headings are kept a size 13</li>
<li>Size 12 is used for the rest of the document</li>
<li> Page align is kept justify</li>
<li>1" margin is applied all around the page</li>
<li>All sections and sub-sections are numbered using the X.X.X... format where X indicates numbers</li>
<li>Document text is single-spaced and the line spacing is 1.5</li></ul>
<h2>1.3 Intended Audience and Reading Suggestions</h2>
The software is primarily for the course teachers and students of a certain department. The course teachers will have full authority to create a new course and update existing courses, the students will be able to download materials and also upload new files (upon authentication) are the intended audiences for whom the software is developed. However, this document is intended for individuals directly involved in the development of the 'Course Material Archive' software since it is a technical document. The document is suggested to be read sequentially but readers can jump to any section they find relevant. It will be convenient for the users to use the software effectively if they go through the system features section of this document although the software is kept simple enough to be understood without any prior knowledge on the document. <br>
<h2>1.4 Product Scope</h2>
The software aims to help the students to get their course materials from the web and also aids the teachers in archiving course materials formulated by them so that the materials are preserved even if lost from their devices. The objective of this software is to allow quick and constant availability of course materials, enable a proper management of course materials in archive, enable quick and easy search of course materials by keywords and finally will reduce the cost in printing the materials. Given the benefits it can be apprehended that this software has a wide scope in storing and managing the course materials. Though it is developed primarily for a single department but it can be easily customized for all the departments of an institution. More advanced features can be added to make the software capable of managing courses of every departments of an institution.  <br>

<h2>1.5 References</h2>
[1] GitHub. 2022. Home • Abrar-Sultan/covid-19_help_service_application Wiki. [online] Available at: <https://github.com/Abrar-Sultan/covid-19_help_service_application/wiki> <br>
[2] Bueteeearchives.net. 2022. BUET EEE Archives - Home. [online] Available at: http://bueteeearchives.net/index.php <br>

<h1>2.Overall Description</h1><br>
The course material archive for the department of ICT is a web-based application that was created with the goal of increasing learning efficacy by making study materials and other related resources freely available to students and relevant departmental faculty members. This is a brand-new product; thus, we will create it from scratch. In the section that follows of this article, we'll concentrate on describing the system from the viewpoint of the product, its functions, the user classes and characteristics, design constraints, assumptions and dependencies.<br>
<h2><b>2.1 Product Perspective</h2></b><br>
The Course Material Archive will serve as a central collection point for course materials, homework tasks, questionnaires from prior years, and other academic files and documents categorized by various courses under their associated faculties. Additionally, students will have the option of adding resources and information to the system as they see fit. This product is designed to help students and teachers by creating a learning environment that will enable them to consistently acquire study resources as needed and contribute to improving the learning environment. This is a self-contained product concept aimed at easy sharing and availability of resources to aid learning by making study resources available for pertinent people without charge under the same department of our university throughout time.<br>
<h2>2.2 Product Functions</h2><br>
<br>
<img src="https://user-images.githubusercontent.com/110101899/185482666-c541f9a5-e526-4d63-9ec9-651edf7dd0ac.jpg" alt="product function user">
 <br>

<b>Fig.2.1: The major users who perform product functions</b><br>
The system handles some fundamental file activities like uploading and downloading files, providing users with unique IDs upon account setup, and doing text searches to locate items. Additionally, based on different sorts of users, various types of functions can be carried out in the following ways-<br>
<h3>Students</h3><br>
<ul type='disc'><li>
To access the course materials stored in the course material archive, students can set up an account. They might view and download from here as per necessity.</li>
<li>They will be able to search for their required materials by typing course name or the teacher’s name.</li></ul>
<h3>Teachers</h3><br>
<ul type='disc'><li>
Teachers will be able to add or delete courses from the system. Other than them, none has the authority to do so.</li>
<li>They will have the option to post or remove files, make them available to students openly or keep them archived secretly, as they see fit.</li></ul>
<h3><bold>System Administrators</h3></bold><br>
<ul type='disc'><li>
System administrators can access, edit, upload and delete files. </li>
<li>System administrators control and manage all user account information.</li>
<li>They have the authority to reject or delete any user account upon security threats or any other problems.</li></ul>
<h2>2.3 User Classes and Characteristics</h2> <br>
There are three different user types in the system:<br>
<ul type='disc'><li>Students</li>
<li>Teachers </li>
<li>System Administrators</li></ul>
The main users of a course material archive are students. They are primarily responsible for posting assignments, previous year's questions and answers, various project files, and idea discussion. They are also the ones accessing study resources made available by the faculty.<br>
Teachers serve as primary content administrator for course material archive. They provide learning materials related to their courses there. Additionally, they have the choice to privately share resources with their colleagues while keeping them hidden from student users. This will allow for communication between various teachers of relevant courses, which will help the teaching systems. The only people with the authority to introduce new courses are the teachers.<br>
The course material archive portal is mostly maintained by system administrators. They don't really contribute much to the course content itself, but they spend more time managing the site, monitoring it for mistakes, and resolving problems as they come up. They are also in charge of the system for keeping course materials.<br>
It is expected that the user is familiar with the basics of accessing and utilizing the internet. The user interface of the tech support system must be known to the system administrator.<br>
<h2>2.4 Operating Environment</h2>
To execute this system, a 64-bit desktop or laptop is a bare minimum requirement. Users of Microsoft's Windows operating system can easily load or visit the website. Windows 7 and all its updated editions are easily able to run this product.<br>
<h2>2.5 Design and Implementation Constraints</h2>
While using the web-based application, there may be limitations. Both the system's creators and its users may have limitations. The limitations consist of the following:<br>
<b>Maximum database size:</b> The database system's ability to store data is essential to the functionality of the system. Because if the information storage limit is surpassed, more files cannot be uploaded. Since there is a lot of data being transferred or saved, choosing the right data management system will result in effective performance. This should be taken into account when choosing which database to employ.<br>
<b>Internet Connection:</b> The application is also limited by the Internet connection. It is essential that there be an Internet connection for the application to run because it retrieves data from the database via the Internet.<br>
<b>Web-based Product:</b> Being a web-based program, it needs working browsers.<br>
<b>Password Protection:</b> All users must have their own individual ID and password in order to access the archive of online course materials.<br>
<b>Development Time:</b> The project to preserve the course materials must be finished in no more than six months.<br>
<b>Operating System:</b> As per client requests, the created system must be compatible with the widely used Microsoft Windows operating system.<br>
<h2>2.6 User Documentation</h2>
This document includes a Software Requirement Specification (SRS) for the course materials archive. The SRS's initial draft, which will be used for the extensions, is this one. Utilizing IEEE standards, this document is currently in the development stage. Some user manuals, interactive sessions, and videos explaining user documentation may be created later, once the project is completed.<br>
<h2>2.7 Assumptions and Dependencies</h2>
All users are assumed to be able to read and write English, be familiar with web browsing, and have access to the internet. As this system primarily relies on the type and version of browser that is installed on the computer, it is advised to use a browser version that supports HTML5. A coordinator known as the system administrator oversees and oversees the system server. One can access it from anywhere. Each user needs a separate username and password to access the course materials archive site. The right operating system, browsers, and text file readers must be installed for the system to function properly.<br>
<h1>3.External Interface Requirement</h1>
<h2>3.1 USER INTERFACES</h2>
Each part of the user interface intends to be as user friendly as possible. The fonts and buttons used will be intended to be very fast and easy to load on web pages. The pages will be kept light in space so that it won’t take a long time for the page to load.<br>
<bold>Login Interface:</bold> There will be an option/button for logging in. Those people that have been given access by the admin can login the page. Teachers and students can login to the page using their ID and password. Admin can make changes in user that can access the site. They will have the authority to control users such as removing a user or adding a new user. If one user enters either her username or password incorrectly then an error message/dialogue box will show in screen. In case a user is not registered yet, he/she can enter the details and register. <br>
<b>Search:</b> The index will be the home page. All the materials available will be managed and stored under specific course name and course teachers respectively. So, course material can be searched via given search box. The user can enter the name of the course or teacher name and all materials will show accordingly.<br>
<b>Categories view:</b> Categories view shows the material/document based on their types. There can also be assignments given by each course teachers, previous year or course questions uploaded by students. Admin can make updates in the page regarding both students and teachers. They can insert new features or remove one.<br>
<b>Control panel: </b><br>
<ul type='disc'>
<li>Both teachers and students can upload materials and make change to the information they provide </li>
<li>But Teachers can make document and materials public or private as they find convenient </li>
<li>It is recommended to have one student representative from each batch to have the authority to upload necessary files</li>
<li>Admin are in control of giving access to students.</li>
<li><b>Integrated Development Environment:</b> Visual Studio Code.</li>
<li><b>Database Software:</b>  MySQL</li></ul>

<h2>3.2 HARDWARE INTERFACES</h2>
<ul type='disc'>
<li>Windows</li>
<li>A browser which supports CGI, HTML5, JSP & PHP.</li>
<li>PC or laptop</li>
In case of the device- <br>
<b>Processor:</b> i3-1115G4<br>
<b>RAM:</b> 12 GB or below<br>
<b>HD:</b> 1 TB or below<br>
<h2>3.3 SOFTWARE INTERFACES</h2>
Following are the software used for the Course Material Archive system. <br>
<table border='1'>
<tr>
<th>Software used</th>	<th>Description</th></tr>
<tr><td>OS</td><td>We have chosen Windows operating system for its best support and user-friendliness.</td></tr>
<tr><td>Database</td><td>We have chosen MySQL to save and store the course teachers and student information. Also, data related to each course.</td></tr>
<tr><td>Development Tool</td><td>To implement this project, we have chosen Visual Studio Code where we do downloads of the top language extensions, which provide language "smartness" in the popular open source, cross-platform code editor. We also have decided to use PHP and JSP.</td></tr>
<tr><td>Application</td><td>To manage MySQL we need XAMPP application.</td></tr></table>

<h2>3.4 COMMUNICATION INTERFACES</h2>
<ul type='disc'>
<li>This project supports all types of web browsers </li>
<li>PHP uses session variables to communicate between pages of the website</li>
<li>Also, the system should be connected to the internet or LAN </li>
<li>The HTPP or HTTPS protocol(s) will be used to facilitate communication between the client and server </li>
<li>Email is another communication interface that will be used</li>
</ul>
<h1>4.System Features</h1>
The Course Material Archive software will store course materials online for an adequate period of time. The software will provide the following features.<br>
<h2>4.1 Basic System  Features </h2>
<b>Log in</b><br>
There will be login options for Teachers, students and admin. A comment box will appear each time for system login. The students will have to mention their ID no. each time for access verifications. The teachers will have to give their unique passwords to maintain the security of the system. In this way each individuals will have their own account to avoid any unexpected entry in the system.<br>
<b>Access File</b><br>
Both students and teachers will able to view, upload and download files under their specific sections. An extra advantage is given to teachers to keep certain files as private (hidden from other users). This feature will allow the teachers to upload confidential files such as exam questions beforehand but keep it out of reach of the students. So teachers have the option to upload a file with customized privacy settings while the students are only allowed to upload a file publicly.<br>
<b>Creating New Courses</b><br>
The teachers will have the full authority to create a new course. Once a file is created all the necessary sections will be automatically generated such as course outline, lecture slides, books, exercises, assignments, previous year questions etc. The teachers and students will then just have to upload files under those sections which makes the work time efficient.<br>
<b>Updating Existing Course</b><br>
The Teachers are allowed to update or delete (purging) an existing course as per his/her requirements. A single course can be accessed by multiple faculty members since the courses are being conducted by different instructor on different semesters. It is kept under consideration that the update made by a certain course teacher does not clash with that of another course teacher. Inconsistencies are corrected if such case arises. <br>
<b>Restoring</b> <br>
The course contents can be recovered and from an existing blackboard course archive file. The course archive files are originated from secondary storage or the central blackboard archive storage. <br>
<b>Search Criteria</b><br>
To access the materials as quick as possible, a search bar is added at the top. The user can either search the course name, course code or the Course lecturer's name in order to jump to a course section directly. Also by searching by student's name the files uploaded in the system by that particular student will appear in the search bar.<br>
<h1>5.Other Non-functional Requirements</h1>
<h2>5.1 Performance Requirement</h2>
<ol type='1'>
<li> The system must accumulate high number of user without any fault.</li>
<li>Optimized search engine. Files can be found easily with the course and course teacher’s name as keyword. </li>
<li>Response to any kind of interaction must take no longer than 3 seconds to appear on screen i.e. minimal connection time.</li>
<li>Response time is calculated from the time user performs a specific action and receives enough feedback from it. </li>
<li>Typical throughput is required as size and timing both are considered along with traffic. </li>
<li>Multiuser application thus, traffic should be maintained.</li></ol>
<h2>5.2 Safety Requirements</h2>
<ol type='1'>
<li> System use shall not cause any harm to users.</li> 
<li> Model checker is used to explore all the possible paths through model and verify the system.</li></ol>
<h2>5.3 Security Requirement</h2>
<ol type='1'>
<li> System will use secure database </li>
<li>Normal users can just read the index page and about us. But they will not be able to access course materials.</li>
<li>Class representative from each batch has the access to add members. </li>
<li>System will have various types of users thus constraint is put on every users.</li>
<li>Public files cannot be edited unless they are owned by the user. All the users can only read and download public files.</li>
<li>Not all users have the feature to choose whether to publish a file with specified privacy.</li>
<li>Some users have permission to delete a corrupted or a wrong/invalid file.  </li></ol>
<h2>5.4 Software Quality Attributes:</h2>
<bold>Availability: </bold> All relevant files should be available when relevant keywords are used to search. Searching specific keyword shall give out details e.g. published date, time, content title and preview.<br>
<b>Correctness: </b> Data accuracy is ensured. Along with students, class representatives have the permission to edit the public files published by students thus they can delete the files if they find anything irrelevant or incorrect.<br>
<b>Usability: </b> Features must satisfy a maximum number of user needs.  <br>
<b>Maintainability: </b> Suitable for debugging. Mainly depends on readability and testability feature. An admin centrally handles both database and other interface. <br>
<b>Reusability</b> Multiple downloads can be done of the same file as well as same file can be uploaded multiple times. Files can also be kept archived or privacy settings can be customized. <br>
<b>Flexibility</b> Smooth work flow between multiple tabs also a user friendly interface. Also multiple browsers can support this website thus its visibility is not a matter of concern. <br>
<b>Adaptability</b> Software behavior is monitored centrally as well as it can modify the same according to changes in operational environment or in the system itself. Searching a file which is not in the database will show search results as well as relevant contents as well. <br>
<b>Portability: </b> Can be run on multiple platforms. Application portability and data portability is ensured. Less effort is needed to port the system instead of new implementation. <br>
<b>Robustness: </b> Impact of operational mistake is ensured as well as erroneous input data is restricted. <br>
<b>Efficiency: </b> Maximum time and storage usability is ensured. A flexible user interface along with flexible features are added which reduces time to search relevant topics. <br>
<b>Readability: </b> Program readability is ensured. Also user-friendly interface ensures ease in using this application. Complexity is reduced to certain limits and errors are also handled centrally by an admin which also reduces error probability. <br>
<b>Adequacy: </b> Limited input from user is ensured. To access the application only a specific id is required to login. Flexible data input is ensured. <br>
<h2>5.5 Business Rules</h2><br>
To access database or to upload a file, following information will be recorded: <br>
<ul type='disc'>
<li>Student ID </li>
<li>Course Teacher’s ID	</li>
<li>Date of upload</li><br>
When a piece of file is removed, then it is completely removed from the database. Following conditions are applied to access the course material archive. <br>
<li>Must be a student or course teacher of ICT department of Bangladesh University of Professionals</li></ul><br>
Others can still visit the website but will not be able to access any course materials. <br>

<h1>Appendix A</h1>
<h2>Glossary</h2> 
<b>SRS: </b> A software requirement specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of test cases that describes the model used as well as user interaction that the software must provide. <br>
<b>OS: </b> Operating System (OS) is an interface between computer user and computer hardware. It manages computer hardware, software resources and provides common service for computer programs. <br>
<b>SQL: </b> Structured Query Language; used to retrieve information from a database<br>
<b>Laravel: </b> Open source PHP framework which is robust and easy to understand<br>
<b>IEEE: </b> Institute of Electrical and Electronics Engineers<br>

















































































































































































































































































































































































































































































































































