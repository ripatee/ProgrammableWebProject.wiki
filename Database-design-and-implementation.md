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

### Database diagram
![database_diagram](https://github.com/ripatee/ProgrammableWebProject/assets/56486102/169868a3-6844-49f7-b5f2-f4e4dad591e4)



### Location

Location is a place where the sensors locate. One location can have multiple sensors.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Id|Integer||Primary key|Unique|| 
|Name|String|Max lenght 64, not nullable|Name of the sensor||| 
|Sensors|Sensor||Sensors that are deployed to the location||Links to sensor -table| 
|Measurements|Measurement||Measurements that are from this location||Links to measurement -table|

### Sensor

Sensor is a table that contains infromation about the sensor that makes the measurements.

| **Name**            | **Type**    | **Restrictions**                      | **Description**       | **Characteristics**          | **Links**                  |
|:-------------------:|:-----------:|:-------------------------------------:|:----------------------:|:----------------------------:|:--------------------------:|
| id                  | Integer     |                                     | Primary key           | Unique                       |                            |
| name                | String(64)  | Not nullable         			      | Name of the sensor     |Unique                        |                            |
| location_id         | Integer     |                                     | Foreign key to Location|                              | Links to Location table   |
| Measurements        | Measurement |                                     | Measurements of sensor |                              | Links to Measurement table|
| SensorConfiguration | SensorConfig|                                     | Configuration of sensor|                              | Links to SensorConfig table|

### Measurement

Measurement is a table that contains information from single measurement made by a sensor.

| **Name**            | **Type**    | **Restrictions**                      | **Description**       | **Characteristics**          | **Links**                  |
|:-------------------:|:-----------:|:-------------------------------------:|:----------------------:|:----------------------------:|:--------------------------:|
| id                  | Integer     |                                     | Primary key           | Unique                       |                            |
| sensor_id           | Integer     |                                     | Foreign key to Sensor  |                              | Links to Sensor table      |
| temperature         | Float       | Not nullable                         | Temperature measurement|                              |                            |
| humidity            | Float       | Not nullable                         | Humidity measurement   |                              |                            |
| timestamp           | DateTime    | Not nullable                         | Time of measurement    |                              |                            |
| location_id         | Integer     |                                     | Foreign key to Location|                              | Links to Location table    |

### SensorConfiguration

SensorConfiguration table contains information about a single sensors configuration.

| **Name**            | **Type**    | **Restrictions**                      | **Description**       | **Characteristics**          | **Links**                  |
|:-------------------:|:-----------:|:-------------------------------------:|:----------------------:|:----------------------------:|:--------------------------:|
| id                  | Integer     |                                     | Primary key           | Unique                       |                            |
| sensor_id           | Integer     |                                     | Foreign key to Sensor  |                              | Links to Sensor table      |
| interval            | Integer     | Not nullable                        | Time inverval when the sensor sends the data |        |                            |
| treshold_min        | Float       |                                     | Minimum threshold for alert |                              |                            |
| treshold_max        | Float       |                                     | Maximum threshold for alert |                            |                            |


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
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Update wiki|Risto Korhonen|2h| 
|Initial draft of DB code|Jeremias Körkkö|3h| 
|Update wiki|Veli-Matti Veijola|0,4h| 
|||| 
|||| 