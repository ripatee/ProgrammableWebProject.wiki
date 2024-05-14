# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: 
 
MökkiWahti (Cottage Watchdog) API is an API for IoT devices, that are used to monitor and watch for remote places. An example could be a summer cottage that has an heatening system to prevent the cottage to freeze during a winter. Or a warehouse that is heated and has water pipes that must not freeze during a winter. It is also possible to use the data to save in energy bills as it's possible to log the temperature and humidity of the building. The API consists from sensors, measurements, locations and alerts as well as from a sensor configuration resourse (this could actually be its own API). Sensor configurations are parameters that are used inside the sensor, ex. measurement interval, communication interval to the API (does the sensor take multiple measurements and then sends them to the API in a single request) and the limit values for the alert when the sensor sends the data immediatly to the user.

The API could exists as an part of a complete IoT ecosystem, that includes sensors that sends data to the API and requests new configurations from the configuration API. The API also provides access to the database to get the sensor data and possible alerts. The ecosystem could have an web-interface to view the data (measurements, locations, alerts) as well as a smartphone application. There could also be an external alert microservice that sends example an SMS message to the user/owner of the sensor if the alert limits are exceeded. And the alert microservice could use another API to actually send the SMS.

We actually have an IoT sensor that is built at the Embedded Systems Project -course, and we would like to use it as a practical example to use the API. The sensor uses cellular LTE-M to send data to the internet (and thus to our API).

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: *Write your text here and draw the diagram*

The API allows to add sensors and locations to the API, and link them together. Sensors generates measurements (data) that is linked to the location where the sensor is deployed. Each location can have alerts defined that if values from the sensors cross the limit it sends an alert to the user.

Each sensor has a configuration resource, that defines the operation of the single sensor. 

Resources the sensor uses should be different from the resources the client uses, as battery powered IoT sensors use different communication protocols to save energy and gain better battery life. A common protocol used in battery powered sensors is CoAP, that has much smaller overhead compared to the HTTP. So probably the resources the sensor uses should be CoAP to increase battery life and to decrease the data rate, as every kilobyte costs when using the cellular connectivity.

![Diagram PWP](https://github.com/ripatee/ProgrammableWebProject/assets/35996699/6decece1-303b-4a0a-93f9-931baeb9811b)

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: 
## original
One client (or a service, as the sensors aren't human driven) for the API could be the sensor that sends the data to the API. Another client could be example the web interface that allows the user to manage the sensors and see the data that is sent from sensors to the API.
## modified by jeremias
Each sensor acts as a client. They are responsible for collecting data from their surroundings and sending them periodically to be saved in the database. The sensor sends HTTP POST requests to Web API endpoints designed for receiving and saving data. Upon receiving a request the API handles the request and if all is well the data point is saved to the database.

Data Alerting is a piece of software acting as a service. When API receives a good new measurement data point from a sensor, it gets the sensor configuration corresponding to the sensor and sends them both to the Data Alert -analysis service using POST. Service receives the values and sees if there have been breaches in the set limits. If no, then no action is taken, if yes the Service sends an alarm to the user via preferred method(SMS, notification, email).

## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2:

### Smartcampus
https://smartcampus.oulu.fi/manage/api/docs/

Smartcampus is an Internet of Things (IoT) network collecting data around the University of Oulu campus and Botanical Garden. It aims to generate large set of data consisting of eg. temperature, noise humidity and motion sensors' data that can be used for research, cost-efficiency planning, air quality monitoring, space monitoring and much more. All of this free of charge and available for all.

Oulu Smart Campus Manage API is a sensor API for IoT sensors. The API allows add and manage devices (sensors) and users. It also provides access to ApiKeys and AuditLog. It claims to be a REST API, but it doesn't have the hypermedia linkage required in REST. 
Not all ROA principles are respected, PUT and DELETE -requests are done by manipulating POST -requests under their resource. 


One client that probably uses this API is https://smartcampus.oulu.fi/manage/. This client is being called the "home" page of the Smartcampus related items and allows easy access for several other functionalities provided by it, including sensor map, data visualization dashboard, API documentation and link to the full collected data.

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Project documentation|Risto Korhonen|2h| 
|Wiki documentation|Veli-Matti Veijola|1h| 
|Wiki documentation fix + graph draft + fixes afterwards|Jeremias Körkkö|4h| 
|||| 
|||| 