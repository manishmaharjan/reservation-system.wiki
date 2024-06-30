# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you must include an auxiliary service that interacts with your API (and possibly the client). 

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 26 points)</strong>
</summary>

<bloquote>
You can get a maximum of 26 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
Application Description: Room Reservation System

The Room Reservation System (RRS) is a website that helps students book rooms for study groups, club meetings, or other activities. It's like an online tool that makes it easy for students to find available rooms, reserve them, and keep track of their bookings.

Goals of the Application:

Make Booking Rooms Easier: The main goal of the RRS is to make it simple for students to book rooms for their activities. It helps them use the rooms available in their school efficiently and avoid double-booking.

Simplify the Reservation Process: The RRS wants to make it easy for students to reserve rooms. It has a website that's easy to use, so students can quickly find and book rooms for their study sessions or club meetings.

Help Students Work Together: By having a central place for room reservations, the RRS makes it easier for students to plan activities together. Everyone can see which rooms are available and avoid scheduling conflicts.

Functionality Provided by the RESTful API:

The RRS uses a special system called a RESTful API to communicate with its servers. This system helps the website do things like:

Find Available Rooms: Students can search for rooms based on when they need them, how big they are, and what facilities they have.

Book Rooms: Students can reserve rooms for specific times and activities, like study sessions or club meetings.

Manage Reservations: Students can see their existing bookings and change or cancel them if needed.

Room Information: The website shows details about each room, like how many people it can fit and what equipment it has.

Security: The API makes sure only students with the right permissions can access the system and book rooms.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

![](https://github.com/amaelkesteman/Image/blob/main/case_diagram.png)

---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://www.hostinger.com/tutorials/best-wireframing-tools">https://www.hostinger.com/tutorials/best-wireframing-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

---

This is the help page that shows up when running the CLI.

![Screenshot from 2024-06-30 18-17-49](https://github.com/manishmaharjan/reservation-system/assets/98772019/72118313-abeb-4275-9012-c8b060f185d7)

The following screenshots show the process of creating a new user, booking a reservation and then deleting it, everything from the CLI.

![Screenshot from 2024-06-30 18-49-53](https://github.com/manishmaharjan/reservation-system/assets/98772019/3c91edbd-290a-459b-ac80-4cd9319556df)

![Screenshot from 2024-06-30 18-50-04](https://github.com/manishmaharjan/reservation-system/assets/98772019/e02d749d-130d-46c9-9022-7dfd19732562)





# Auxiliary Service


## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 

</bloquote>

</details>

---

Reduced User Workload:

Automating the reservation process significantly reduces the burden on users, sparing them from the repetitive task of manually reserving each week.

Eliminating the need for users to remember to book at regular intervals enhances user convenience and improves the overall user experience.

Preventing Forgetfulness:

Users may forget to reserve on time due to various reasons such as being busy or distracted. Automatic reservation ensures that desired time slots are 

secured without relying on user intervention, thus preventing missed reservations.

Resource Optimization:

By automatically reserving rooms, the service helps optimize resource utilization by ensuring that time slots are utilized efficiently and that there are 

minimal instances of unused slots or reservation conflicts.

This optimization extends to other resources such as equipment, where automatic reservation helps in their efficient allocation.

Reduced Human Errors:

Manual input errors are a common occurrence when users directly interact with the API for reservations.

Implementing an automatic reservation service minimizes the risk of such errors, ensuring that bookings are accurate and free from mistakes.

API Complexity:

Direct API usage can be daunting for non-technical users, potentially leading to usability issues and errors.

Implementing an auxiliary service like Weekly Automatic Reservation simplifies the reservation process for users by abstracting away the complexity of 

direct API interaction, making it more accessible and user-friendly.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: *Put your diagram here*

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Working on wiki|Amaël Kesteman| 1 hour     | 
| Client Description         |Amaël Kesteman|3 hours| 
|Design and implement the tests| Manex | 12hours| 
|Design and implement the client| Manex| 10hours| 
|||| 