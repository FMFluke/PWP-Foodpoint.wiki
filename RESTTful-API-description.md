# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

In this Chapter you must describe JUST the RESTful API, NOT THE CLIENT. Remember that client and Web API should be totally decoupled.

<h3>Chapter GOALS:</h3>
<ol>
<li> Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API will be used in the project</li>
</ol>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 8 points)</strong>
</summary>

<bloquote>
You can get a maximum of 8 points after completing this Chapter. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API description
## Overview
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the Web API briefly and comment which is the main functionality that it exposes to clients. Focus in the Web API not in the application which is using this API. Take into account that in the end, a WEB API is an encapsualted functionality as well as the interface to access that functionality. This section CANNOT include a description of an application or client that uses the API.  

Justify also why you want to implement this API. Comment why a developer would like to integrate this API into their application. Try to "sell" the API to your potential customers.

A really short version of an overview for the RESTful Web API could be:

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] Clients using this service may implement applications similar to [...]“</em>


Remember: The general description IS NOT just a description of the functionality. Try to market your API to potential customers.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.0 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2 points in this section</strong>
<ul>
<li>The description is clearly written and explains what the API is for: <strong>0.5</strong></li>
<li>The description includes a clear justification of why this project is useful. Why do you want to build this API:</li> <strong>0.5</strong>
<li>The description describes an API - not an application or client: <strong>1.0</strong>
<ul>
<li>This means that the description is written in terms of the functionality it makes available for clients, and internal working of the API</li>
<li> <em>tip</em>: don't think about human users when writing the description - think about machines </li>
</ul>
</li>
</ul>
</bloquote>

</details>

---

:pencil2: *Write here your description*

Foodpoint Web API offers ability to manage, rate, group and search for food recipes based on various different criteria. Each recipe can contain information about title, category, ingredients or even ethnicity. Recipe can be looked up and rated by anyone. The overall rating will be calculated and can also be accessed using the API. Foodpoint API provides search functionality that support many filters such as ingredients, keywords or ethnicity. The API also provides functionality to add more recipes or create a collection. This API service will be helpful in providing functionalities related to dynamic recipe search and management, which can be integrated into many different applications. Clients can use this service to implement applications that benefit from complex food recipe search, such as dietary control or meal suggestion. It is up to the developer's creativity to utilize these functionalities in developing their client application.

## Main concepts and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users. This section will be used in Deadline 3 to generate the list of resources. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be:

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows easily the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it.


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.5 points:</strong>
<ul>
<li>Concepts are named and described: <strong>0.5</strong></li>
<li>Relations among concepts is clear: <strong>0.5</strong></li>
<li>A diagram that shows relations between concepts is provided: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text and draw the diagram*

The API contains a list of recipes and a list of users. Each user can create new recipes, rate a recipe, or create a collection that contain different recipes. Each recipe will contain one or more ingredients, and will specify a title, a category, and an ethnicity. It will also keep a rating which will be in range of 1 to 5. A user has basic information such as name, and has a list of 0 or more collections that has been created. Each collection has one or more recipes. A user will also has a list of recipes that has been created by him or her, which may contain 0 (in case no recipe has been created by this user) or more recipes.
[[/uploads/448d6edbd82d4784e9aff04dcbb1c60c/fp_concepts_diagram.png|Concepts and Their Relations]]

## API uses
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients that could use your Web API. You must explain here which is the functionality provided by the client, and how use the Web API to implement this functionality.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.0 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>2 points</strong>
<ul>
<li>The client descriptions are written clearly and explain what they are for: <strong>0.5</strong></li>
<li>Descriptions outline what parts of the API each client uses, and how: <strong>1.0</strong></li>
<li>At least two more examples of clients are provided (1-2 sentences per client):<strong>0.5</strong></li>
</ul>

</bloquote>

</details>

---



:pencil2: *Write here your text*


1) A magazine which provides users with suggestions for a healthy lifestyle by offering healthy food recipes can utilize our foodpoint web API to search for suitable food recipes. This client can make use of the Foodpoint API’s search functionality that supports many filters based on ingredients, keywords or ethnicity to search for Food items having good nutrition value along with cooking techniques. They can also utilize the create collection functionality provided by the API to provide dietary control suggestions or Vegan diet suggestions.


2) A mobile application which helps users to explore various cuisines offered in different parts of the world. Users can search for recipes from the restaurants where they want to visit. Foodpoint web API offers a unique feature to review recipes by the customers who had experienced the food and so users can include ratings for the food experienced which will be helpful for the new travellers.

3) A food blog which offers a wide variety of recipes based on seasons and continents. They can offer a wide variety of recipes and describe how to make that food in an easy way which is understandable to the users. This client can make use of the service provided by Foodpoint API to make a collection of recipes for each season or can find popular recipes from each continent.


4) A social media channel which can integrate Foodpoint API to find the recipes for local dishes made by people along with the photos and preparation method posted by people. Other users can search for the recipes made by people and can filter by area to find already posted food recipes.



## Related work
---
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

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2.5 points</strong> in this secton:
<ul>
<li>The selected API is similar or related to the project topic: <strong>0.5</strong></li>
<li>The API classified correctly, and is described in terms of offered functionality: <strong>1.0</strong></li>
<li>An example of a client that uses this API is provided, explaining briefly what it does: <strong>0.5</strong></li>
<li>An additional API is provided <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text*

BigOven Recipe API (http://api2.bigoven.com/web/documentation) is one of the commercial example that have resembles with functionality of our API, BigOven Recipe API provides third-party websites and products with access to 500,000+ recipes with features like search recipes by ingredient/title, fetch and update grocery list information and, display recipes in detail, including photos and ratings, on website or mobile application.
BigOven Recipe API comes under the category of "CRUD Rest API" because they are neither applying hypermedia concepts nor fallowing purely rest principles.Moreover, BigOven is not hypertext driven and a truly restful API should be hypertext driven.
According to BigOven claims that, 3,000+ food bloggers and food-related websites around the world are using their services, for example. 1finecookie.com and 2sistersrecipes.com .

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Overview|Sirapop|hours<8|
|Main concepts and relations|Group work|hours<6 per each|
|API uses|Clement|hours<8|
|Related work|Laiq|hours<8|
||||
