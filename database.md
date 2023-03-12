# Database Structure
<!-- 
Write about you modelled your database.

* What data types are you using based on your input fields?
* How did you structure your database (datamodel)?
* What does the document structure look like in MongoDB?
* Did you use multiple collections?

It can be helpful to visualize the database with diagrams or screenshots of your cluster. -->

Ik heb in MongoDB 1 cluster aangemaakt waarin 1 database zit die maar 1 collectie heeft. Deze collectie heet ‘users’. In de ‘users’ collectie zitten alle account gegevens van mensen van de matching app. Alle documents in de collectie bestaan uit de volgende fields:
* _id 
* firstName
* lastName
* Email
* Password
* Characteristics 
* Location 

Het zijn allemaal strings behalve de _id. Die word vanzelf door MongoDB aangemaakt. Elke gebruiker heeft een uniek _id. De _id bestaat uit numbers.