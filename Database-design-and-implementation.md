# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: 

The database will initially have three models. The User, Room and Reservation models.

Starting with the User model, this model will determine the user entity. 

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| id               |   int    |    not nullable              | Unique identifier for the entity             |    |    Primary Key             |
| username         | varchar  | 100 characters, not nullable     | Unique username of the user                          |         UNIQUE                   |           |
| email            | varchar  |  120 characters, not nullable   | Email address of the user                     |            UNIQUE                      |           |


The Room model, stores all the necessary information to represent a room.
|**Name**      | **Type** | **Restrictions** | **Description**                                   | **Characteristics** | **Links** |
|:------------:|:--------:|:----------------:|:-------------------------------------------------:|:-------------------:|:---------:|
| id           |   int    |      not nullable            | Unique identifier for the room                    |          |        Primary Key   |
| room_name    | varchar  |  100 characters, not nullable    | Unique name of the room                           |              UNIQUE             |           |
| capacity     |   int    |   not nullable   | Maximum capacity of the room                      |                     |           |



The reservation model, stores information about the reservation, containing information from the room that was reserved and the user who reserved it. With the time information too.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| id           |   int    |     not nullable             | Unique identifier for the reservation              |          |  Primary Key         |
| room_id      |   int    |    not nullable     | Foreign key referencing the room table             |   UNIQUE                | Foreign Key room(id) |
| user_id      |   int    |  not nullable                 | Foreign key referencing the user table             |          | Foreign Key user(id) |
| date         |   date   |    not nullable     | Date of the reservation                           |         UNIQUE                     |           |
| start_time   |   time   |   not nullable      | Start time of the reservation                     |         UNIQUE                     |           |
| end_time     |   time   |  not nullable         | End time of the reservation                       |         UNIQUE                     |           |


In this last table, the unique characteristic ensures that no room will have more than one reservation at the same time, as it is composed by more than one element.

In addition, it should be noted that we have incorporated cascade deletion functionality for the Reservation model. This ensures that upon deletion of a Room or User instance, any associated Reservation instances are automatically removed from the database.

:pencil2: 
The relationships between the models can be found here:

![Database diagram](https://github.com/manishmaharjan/reservation-system/blob/dcd93e438efdc0bc39d4aaa1b392ed30b204ceec/Wiki%20images/diagram.png)

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|          **Task**          |   **Student**   | **Estimated time** |
|:--------------------------:|:---------------:|:------------------:|
|   Designing the database   |      Manex      |         5h         | 
| Implementing the database  |      Manex      |         5h         | 
| Writting the documentation |      Manex      |         1h         | 
|    working on database     | Manish Maharjan |        4.5         | 
|                            |                 |                    | 