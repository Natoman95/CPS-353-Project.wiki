## Problem
Scholars don't have a good centralized way to keep up-to-date with all the articles and books being written in their department. It's also difficult for would-be Scholars to discover the primary sources and foundational texts for a given topic without knowing someone in the field.

## Solution
I propose to create a site that combines the resources of a wiki for scholars with the personalized experience of a social network.

## Project Description

**Institutional Login**

Users will create accounts linked to their institutions so that content can be filtered by relevance and availability.

**Wiki**

Each department will have its own wiki, with smaller sub-wikis for each field of study within the department. In these wikis will be lists of primary and secondary texts, both foundational and more recent, available for the budding researcher with links to various databases, journals, and libraries where the resources are available. Depending upon which institution a user is a part of, links to various journals and databases will be highlighted as available or not available through their institution, so the student knows immediately if they can obtain a resource quickly and without expense.

**Social Network**

Each user will also be able to follow and be followed by other scholars or students across departments. Users may post links to articles, books, or book reviews they found useful in their studies. Users can leave their feed unsorted, so that they may see all their friends posts regardless of institution or department. Or users can sort by department, university, topic, or some combination. As with the wikis, links to books and articles posted by other users will be highlighted depending on the user's institution so that they know whether it is available to them.

## Domain Objects

**Wiki Page**

Domain Object Relations
* Knows what database or journal a link corresponds to
* Knows what department it relates to

**Department**

Domain Object Relations
* Knows about sub-topics
* Knows about related wiki-pages

**Post**

Domain Object Relations
* Knows what department the post relates to
* Knows what database or journal a link corresponds to

## Users

**Student**

Goals
* To discover primary and foundational texts for a certain topic
* To find new areas of interest within a department
* To follow famous scholars in a field

User Relations
* Following other scholars or students
* Institution

Domain Object Relations
* Has a few favorite departments
* Creates posts and knows of past posts

**Scholar**

Goals
* To keep up-to-date with the work being done in a field
* To do up-keep on departmental wikis
* To post their own work

User Relations
* Follow other scholars or students
* Institution

Domain Object Relations
* Has a few favorite departments
* Creates posts and knows of past posts

**Institution**

Goals
* To promote its top scholars' work
* To keep statistics on the work done under its umbrella
* To gain new students or scholars

User Relations
* Has a list of scholars and students
* May relate to sister institutions

Domain Object Relations
* Has many departments
* Creates and knows of past posts

## Possible API's

I need a way for user posts including links to generate previews of the site they link to.
https://www.linkpreview.net looks like it can do just this.