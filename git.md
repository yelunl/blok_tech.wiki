# Version Control
<!-- 
Write about how you version control your application.

* Do you use different branches for different features?
* How do you write your commit messages?
* When do you commit? 

Additionally you can explain how you use GitHub.

* Do you use the commandline and what commands do you typically use?
* Do you use a GUI or the version control build into your code editor?

Did you encouter any problems while setting up GitHub?

* Are you using SSH or personal access token?
* Did you have any merge conflicts or problems when merging? -->

Om versie van mijn project te beheren gebruik ik Git en GitHub. Om verbinding te maken met GitHub heb ik gebruik gemaakt van een fine-grained personal access token en verbinding gemaakt via HTTP. Dit opzetten duurde wel even omdat ik niet wist hoe ik de fine-grained personal access token op de juiste manier moest instellen en welke rechten ik moest geven. Na een aantal keren geprobeerd te hebben en simpelweg alle rechten aan mezelf gegeven te hebben, heb ik het aan de praat gekregen.

Ik gebruik Git via de terminal

Meest gebruikte code voor git in de terminal zijn:

`1. git add . `

Hiermee push ik alle bestanden die zijn aangepast naar de staging area

`2. git commit -m "beschrijving commit"`

Alle bestanden in de staging area worden worden opgeslagen in de git repository met een korte beschrijving

`3. git push origin main `

De git repository word gepusht naar GitHub.

Omdat ik maar 1 feature van de gehele applicatie werk gebruik ik maar 1 branch en dat is de main branch. Hier push ik al mijn werkt naartoe. 

Ik commit wanneer ik een klein stukje van mijn feature af heb en zet er een commit message bij wat kort beschrijft wat ik net af heb gemaakt. 

Ik heb tot nu toe geen merge conflict gehad. Ik maak geen aanpassingen in GitHub zodat ik dergelijke merge conflicts kan voorkomen. 