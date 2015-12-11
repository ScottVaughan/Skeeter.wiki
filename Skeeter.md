**Description**

Skeeter is a community based, social network, startup. The app will differentiate itself from other competitors through three key niches: • User Interface/Experience • Competition • Charity: the more a user uses the site, the more Skeeter gives. To meet the requirements of this class we focused on the first niche by learning the essential tools to build a simple prototype user interface.

_User Interface/Experience_

How does it work? As a new user logs in, they are redirected to the browse page. From here they should have the option to select different canvases that are titled according to different subjects, i.e. "Donald Trump: Americas next dictator or Hero", "DisneyWorld: tips for your next trip". The user then double clicks the canvas of interest. This takes them to the subject’s canvas. A canvas is a virtual bulletin board (that allows the user to zoom or scroll indefinitely). The user can click on the canvas to create a tag. A tag is a rectangular box with the users profile picture and a comment. Each canvas will consist of other users clicking and posting their own view on the subject.

Profile is not implemented for this class. It allows the user to check their stats (e.g. how many canvases they’ve visited, trophies collected, etc.) and customize their tag.

_Competition_

The site will have an achievement page. A table of current objectives (e.g. get 100 likes from a post) and the accompanying trophy. It is not implemented for this class.

_Charity_

A distant feature that we hope to see come to fruition as Skeeter becomes more profitable. Instead of paying our users for the content they provide, we donate in their name to a charity. At the end of each calendar year the homepage will list how much the site raised as a whole.

**Database Schema**

We used an object-relational mapping database with mongoose. The only data that we implemented was registering and storing a user’s name and password. The JSON format: 
    { _id: userId, username: string, index, unique,s userpassword_hash: string } 
In order to run server.js, you have to have MongoDB installed and running on your computer. There is no REST API because the database is dependent on the current user, until future updates.

**Future Work**

We plan on restarting the application now that we are more familiar with the process and structure of web development. We will start by implementing each page one at a time in its entirety before connecting it with the backend. The other key niches that we were unable to get too in this class will be implemented. We are anticipating a new approach to implementing the canvas functionality with pure CSS and JavaScript.
