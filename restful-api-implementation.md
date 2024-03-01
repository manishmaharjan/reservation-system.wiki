# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|  Resource name       | Resource url        | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:       |:--------------------:|:--------------------:|:-----------:|
|RegisterUser          |/api/user/register/  |     Registers a new user and returns the corresponding 'Api-key'       | POST                     |  Yes                    |             |
|GetReservations       | /api/reservations/  | Returns the booked reservations from an user with the option of doing a custom filtering.                   |        GET               |   YES          |
| CreateReservation | /api/reservations/<room:room>/ | Creates a reservation with the provided information, only if there are no constraints violated. | POST | YES|
|DeleteReservation  | /api/reservations/<room:room>/<int:reservation_id>/ | Deletes the reservation with the provided id. | DELETE | YES|


* RegisterUser:

Registers an user with the 'username' and 'email' provided in the headers. If the registration is done correctly, this meaning that duplicate usernames
and email format are checked, an api key will be created and returned in the header 'api_key'. For the moment, this will be the only time the api Key 
will be displayed, so the user must save it.
For example, this would be an appropiate way of registering an user.

`curl -X POST \
  http://localhost:5000/api/user/register/ \
  -H 'Content-Type: application/json' \
  -d '{
	"username": "User 3",
	"email": "example3@example.com"
}'`

* GetReservations:

As explained, this methods returns the booked reservations of the user that makes the request. The authentication is made via api-key, and the user has the option of filtering the reservations with the arguments "start_date" and "end_date".
If these are not introduced the reservations within the next year will be shown.

Below there is an example of how to do a proper request to this endpoint:

`curl -X GET   'http:///localhost:5000/api/reservations/?start_date=2024-02-22&end_date=2024-03-01'   -H 'api-key: <actual api key>'`



* CreateReservation:

This endpoint needs an api authentication by an user, and the room name is needed on the <room> url parameter. 
After this, the fields "date", "start_time" and "end_time" are needed on the body. The format for
the date is YYYY-MM-DD and for the time HH:MM. After making a request to this endpoint with the proper body,
a reservation will only be created if no other previous reservation interferes with the provided timespan,
and if the provided timespan is not longer than the "max_time" attribute of room.
Also to mention, that if the start_time time is later than the end_time, the system
will understand that you are trying to book a reservation from today's start_time, 
until tomorrow's end_time.

Below there is an example of a proper call to this endpoint:

`curl -i -X POST \
   -H "Api-key: <actual api key>" \
   -H "Content-Type: application/json" \
   -d '{
        "date": "2024-03-1",
        "start_time": "12:00",
        "end_time": "14:00"
      }' \
   'http://localhost:5000/api/reservations/Room 2/'`
   
* DeleteReservation:
This endpoint also needs api key authentication, the room name will go in the 
<room> url parameter, and the id of the reservation to be deleted will go in the <reservation_id> url parameter.
If there is a reservation with the provided room and id, it will be deleted.

Here is an example of how to do a request:

`curl -i -X DELETE    -H "Api-key:<actual api key>"  
'http:///localhost:5000/api/reservations/Room 2/4/'`




---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

:pencil2: *Write your text here*

Our API demonstrates several key aspects of RESTful design principles:

- Addressability: Resources are identified via distinct URLs, adhering to REST's primary principle. For instance, /api/user/register/ targets user registration, while /api/reservations/ focuses on reservation retrieval.
- Uniform Interface: The API establishes a consistent interface by using JSON for resource representation and leveraging standard HTTP methods, such as POST for resource creation and GET for resource retrieval. Augmenting with PUT and DELETE methods for full CRUD (Create, Read, Update, Delete) functionality has also solidified our RESTfulness. This has helped in predictability and also simplifies API interaction.
- Statelessness: The server remains stateless, refraining from storing client-specific state across requests. Instead, it relies on API keys within request headers for authentication and authorization. This promotes scalability and simplifies server architecture.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: We chose to employ a URL converter for the 'room' parameter in routes like /api/reservations/<room:room>, enhancing implementation clarity and readability. On the other hand, for parameters such as 'reservation_id' in routes like /api/reservations/<room:room>/<int:reservation_id>/, we abstained from using a converter as it would introduce unnecessary complexity and offer minimal benefit to the codebase, potentially compromising efficiency.

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: Our authentication scheme is designed around the use of API keys for secure access to our resources. Each resource in our API is protected by API key authentication, except for the registration method, which is open to all users. Admin privileges are assigned via API keys, providing elevated access to certain functionalities within the API. This decision ensures strict access control and prevents unauthorized access to sensitive data and operations.

Regarding API key distribution, we plan to implement a secure process where keys are generated for authenticated users upon registration or account creation. Additionally, an endpoint will be provided for users to request API keys after identity verification. Users will have the ability to manage their API keys through dedicated endpoints, including actions such as key generation, revocation, and viewing usage statistics. This approach aims to balance security with user convenience, ensuring that only authorized users with valid API keys can access protected resources while providing administrators with the necessary tools to manage access effectively.

---

## Resources allocation
|                **Task**                |   **Student**   | **Estimated time** |
|:--------------------------------------:|:---------------:|:------------------:|
|     Adding api-key authentication      |      Manex      |         3          | 
|    Adding GetReservations resource     |      Manex      |         2          | 
|   Implementing RegisterUser resource   |      Manex      |         1          | 
|   CreateReservations resource added    |      Manex      |         10         |
|          Working  on the wiki          |      Manex      |         3          |
|        Implement url converter         |      Manex      |        0.5         |
| working on API implementation FOR CRUD | Manish Maharjan |        5.5         | 
|        working on wiki for REST        | Manish Maharjan |        3.5         | 
|      Debugging API implementation      | Manish Maharjan |        5.5         | 
|     working on code documentation      | Manish Maharjan |        4.5         | 
|           working on pylint            | Manish Maharjan |        5.5         | 
|   re-writting code and code cleanup    | Manish Maharjan |        3.5         | 
|              Testing part              |      Amaël      |         5          |


