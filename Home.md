# Festival planner:
## My inspiration:
When I look at myself, I notice that I am not the best planner. I often completely forget or think about it in the last couple of days when I planned something. This is because I am either to lazy or I find it to much work to put something in my calendar. Even so my friends and I like to go to a festival or give a party from time to time. For me personally it would be nice to have a place where I can look at upcoming festivals, order a ticket for those festivals and even put the date directly into my calendar. 

## The project:
I am going to make a website where you can view upcoming festivals. There will be two kinds of users on the website: A normal user and an Admin. When the normal user visits the website, he/she will be presented with a list of upcoming festivals. This page will contain standard information about festivals like name, price, date, weekday and time. For more information about a specific festival you can click on the item in the list and it will take you to a detail page. The detail page will be a standard page that contains some more information about the festivals like description, link to official website, the line-up and a button that will put this date directly into you google calendar. An admin user when logged in will be able to manage the data for upcoming festivals.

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
