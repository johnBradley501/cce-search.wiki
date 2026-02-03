# The cce-search wiki pages.
Welcome to the cce-search wiki! Here you will find a limited amount of documentation about cce-search.

The project supports the creation of the a dynamic search mechanism for the CCEd project.  As the README document
says:

For years CCE has been published through a Tomcat web server, and provided searching facilities by running queries on the backing MySQL database.
When the website was changed to a static site (made up only of HTML, images, CCS and JavaScript pages) the server which provided a search
access for the data was no longer available.  To replace this, a set of pages were created that exploited data stored as JSON and generated
from the original MySQL database, and then drew on this JSON data via JavaScript code.

All the code for this is contained in this repo.

There are two software components here.
* First, there is python code that creates the data that powers the dynamic search (expressed in JSON).  This code is in the project's src folder.
There is a bit of documentation about it [here](/johnBradley501/cce-search/blob/main/doc/srcOverview.md).
* Then, there is a set of web pages that exploit this JSON data to support the search.  The code for this is meant to run in the user's browser, and is in JavaScript.  It is contained within a fragment of the overall CCE website, and can be found in the "site" folder.
