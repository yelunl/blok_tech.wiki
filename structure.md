# Application Structure
<!-- 
Write about how you structured your server and the client / server flow.

* How does the client / server flow work in your application?
* What data gets send form the client to the server? 
* What do you do with the data on the server? (clean / filter etc.)
* How did you structure your routes (did you mvc)? -->

<img src="./images/structure.png" width="375px" alt="structure">

In de client side zitten vooral formulieren die via post requests naar de server word verstuurd. In de server worden de verstuurde data gecontroleerd of ze in de database bestaan of niet. Aan de hand daarvan doet de server iets met de gegevens zoals opslaan of een nieuwe pagina renderen.