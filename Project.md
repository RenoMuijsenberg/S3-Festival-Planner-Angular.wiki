# Festival planner:
## Mijn inspiratie:
Zelf ben ik niet de beste planner en vaak vergeet ik iets of kom ik pas in de laatste paar dagen er weer achter dat ik iets geplant heb staan. Dit komt doordat ik vaak geen zin of het te veel moeite vind om iets in mijn agenda te zetten. Toch houden mijn vrienden en ik er wel van om op zijn tijd naar een festival te gaan of een feest te geven. Voor mij zou het dus heel handig zijn als je een globale plek hebt waar je kunt kijken voor een geschikt festival, dit kunt reserveren en het vervolgens door op een knop te klikken dit automatisch in je agenda komt te staan. 

## Het project:
Een website waarop je makkelijk een overzicht krijgt te zien van festivals die binnenkort zullen plaats vinden. Er zullen twee soort gebruikers op de website zijn: een standaard gebruiker en een admin. 
De standaard gebruiker krijgt wanneer hij/zij de website bezoekt een overzicht van festivals die binnenkort zullen plaats vinden in een lijst. Deze pagina bevat de standaard informatie van het festival (naam, datum, plaats, tijd). Voor meer informatie over het festival kan de gebruiker op het festival klikken om vervolgens naar een diepte pagina te gaan. Op deze diepte pagina is informatie te zien zoals: beschrijving, prijs, link naar officiële website en knop om datum direct in agenda toe te voegen (google kalander api).
De admin gebruiker kan alles wat de standaard gebruiker ook kan plus nog het aanmaken, updaten, verwijderen van de festivals.


## User story’s:

As a hardcore fan, I want to get a view of the up next hardcore festivals when is visit the site so that the hardcore fan can get an easy overview of coming festivals.
Acceptance criteria: 
* Foreach festival it contains basic information such as name, date, time, price
* The festivals are sorted based on date with the most upcoming date first
* When no festivals are coming show message

As a hardcore fan, I want to be able to view a detailed information page of a festival I clicked so that I can determine if the festival matches my requirements
Acceptance criteria: 
* When I click on a festival in the quick view it takes me to a detailed page about this festival
* The detailed page contains the name, date, time, price, location, description, line up

 
As the administrator of the website, I want an admin panel where I can manage all festivals so that the hardcore festival fan can easily see all the festivals
Acceptance criteria: 
* There will be a page for admin only where he can manage the festivals
* The admin can create new festivals with the information: name, description, price, date, time, location, line-up within the admin page
* The admin can delete festivals within the admin page
* The admin can update festivals within the admin page

As a hardcore festival fan, I want to be able to easily add a festival I booked to my calendar app so that managing my time gets better
Acceptance criteria: 
* A button will automatically put the festival with name, time and date in my google calendar. 
