*Quick transposition of "project functionality.docx"*

**Landing Page:**
* Search by keyword
* Login/open account
* Recommendation
* A picture gallery containing a few pictures with different activities.  User could select picture and take them to activity seen.  User
* Links to user login/open account, recommended activity, related keyword activities, selected pictured activity

**Activity Page:**
* Scrollable picture gallery on the left side
* Go to user home link tab
* Display Activity Name
* Guides tab that would display guides 
* Meetup tab that would display meetups
* Deals tab that would display Deals/Advertisements
* Links to user home, activity guide or meetup or deal
Start / edit guide/meetup/advertisement page:
* Displays title/description/keywords/gallery/location
* I’m thinking this should be a popup page.

**User guides page:**
* Will display the guides/meetups user has started.
* Button to start one.
* Not shown but this page could also have tabs.

**User home page:**
* Search box to search keywords.
* Tab links to different activities, I used sports and adventure tabs in wireframe.
* Tab links to messages, user guides(my guides), user meetups(my meetups).

**Data objects/model:**
* Account (super class) – UserAccount(subclass), AdminAccount(subclass), BusinessAccount(subclass)
* * Attributes: Name, Password, Messages, Meetups, Guides, Ads(BusinessAccount)
* * Methods: getMessages, get Meetups, getGuides, getAds, 
* Picture class
* * Method: getPicture
* Interest Class(super class) – Activity(subclass), Meetup(subclass), Advertisement(subclass)
* * Attributes: User, likes, date, comments, category, keywords, title, description, location
* * Methods: 
