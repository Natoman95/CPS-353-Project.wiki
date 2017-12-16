## Search Domain Objects & Get Details
* Navigate to [http://localhost:8808/user/home](http://localhost:8808/user/home)
* Click the search icon in the top right corner of the page
* Search for academic works related to some topic in the "Academic Works" search bar
* A list of ten results will appear in a table
* Click one of these titles for further details about the work, such as author and year
* Navigate back to the search page with the back button in the top left corner
* Search for existing wiki topics among the "institution" users in the system using the "Wikis" search bar
* A full enumeration of the existing wiki topics can be found in DatabaseService.cs
* The search will return matches based on wiki topic titles
* Wikis are organized in a hierarchical manner. Each wiki has other subtopics that branch off from it
* The search only searches through the root level of wikis (I could have done this recursively or maintained a static list of all wiki topics like I have with users, but it seemed best to keep track of wiki topics relationally. Querying such a relational list is a job best left to a relational database, which is why I've kept the querying simple here.)
* Click on one of the topics for more details on its department, description, etc.
* Navigate back to the search page with the back button in the top left corner

## View a User's Domain Objects
* Navigate to [http://localhost:8808/user/home](http://localhost:8808/user/home)
* Click the "login" button
* Login using one of the "institution" users listed in DatabaseService.cs
* You will be redirected to the profile page where data about the institution will be listed, along with a list of Departments that belong to the institution

## Add Domain Objects to a User
* Navigate to [http://localhost:8808/user/home](http://localhost:8808/user/home)
* Click the "login" button
* Login using one of the "student" or "scholar" users listed in DatabaseService.cs
* Once you are redirected to the profile, you will see a button labeled "Add Department"
* Type in the name of the institution and the department you would like to add in the text boxes above this button
* If the department and institution exist, then that department will now be listed on the profile page

## Login
* Navigate to [http://localhost:8808/user/home](http://localhost:8808/user/home)
* Click the "login" button
* Login using one of the users listed in DatabaseService.cs
* You will be redirected to the profile page where data about the user will be listed

## Register
* Navigate to [http://localhost:8808/user/home](http://localhost:8808/user/home)
* Click the "login" button
* Once on the login page, click the "register" button
* Select the type of user you would like to create and supply the required information
* Click the "register" button
* The information you just entered should be displayed for you on the "profile" page

## Edit Profile
* Navigate to [http://localhost:8808/user/home](http://localhost:8808/user/home)
* Login or register
* Enter new text in any of the text fields on the profile page
* Click the "save" button and the new data will be saved to the user
* If you navigate away from the profile page and back again, the data will still be there unless you restart the server

## Navigation
* No profile page can be reached by clicking buttons on the page or navbar without first logging in
* If you click the profile icon while on the search page without having logged in, you will be redirected to the login page
* You may, however, still access the search page and perform searches
* Clicking the "logout" button on the profile page will clear your user as the active one, and you will no longer be able to access that user's profile without logging in again
* However, any page can be reached by typing the url directly into the url bar, even a given user's profile page