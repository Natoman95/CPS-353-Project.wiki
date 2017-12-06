## User-To-Domain Relationships
One of the only significant User-To-Domain relationships in this web app, now that the social aspect has been removed, is the relationship between User objects (Scholars, Students, Institutions, etc.) and departments. Institutions typically have departments. But users may also have a list of their favorite departments, so they can access the wiki pages within them.

The other important User-To-Domain relationship is User-to-wiki, which does not yet exist.

## Testing User-To-Domain Relationships
Log in as any of the three existing users listed in the startup.cs file, which initializes the mock database. This will take you to that user's profile page. At the bottom of the page is an option to add a department to the user's list. Enter the title of the institution and the name of the department you wish to add and click "Add Department." If the user is not an institution, and the department exists as a part of a given institution, that department will be linked to the user and displayed on the user's profile page.

An institution cannot yet add a department via the same means since the process of adding a department makes sure the department exists as a part of another institution.