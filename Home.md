# PMDB - Personal Movie Database
**Angular Edition**
***

PMDB provides a way to create a lists of movies which can be tagged with any number of attributes. Those lists can be searched, shared with other users, and associated and populated from movies listed on the Internet Movie Database (IMDb). Theses lists can be imported and exported from and to MS Excel files, and if so desired, stored by PMDB on the Amazon Web Services (AWS) cloud. Whether you are out, unsure if that movie on sale is already in your movie cabinet, or want a friend to be able to see what movies you have, the Personal Movie Database provides you web based mobile friendly access to your movies (assuming you keep your movie collection list up to date).

PMDB is still a work in progress. Some features may still be under development. This is noted below in the lists of what this project demonstrates and does not demonstrate. You can also check out the project page to see what features are still in the works, or to add new issues or features you think the project needs.

This project is not affiliated with the Internet Movie Database (IMDb) nor the Open Movie Database (OMDb).

## PMDB Architecture Versions

There will soon be two versions of the PMDB application (with a third in planning). To the user, all versions provide the same basic functionality with the same back end data. The difference is in the architecture of the application. The initial version of the application is a strictly Spring MVC architecture. This version, described in this document, utilizes a Single Page Application (SPA) built with Angular with back end services provided by REST services written with Spring Boot. The third and final planned version will reuse the front-end UI from this version, but will break the back end services into containerized microservices with Spring Cloud and Spring Boot.

## Choices Supporting Development

It is a huge benefit of Angular to be able to use "ng serve" to run just the front end Angular app and see updates from code changes almost immediately while developing.  However, to support being able to use "ng serve" in this project, some initially unplanned changes needed to be made to the architecture.

This version of PMDB still relies on Spring Security for session management.  This works fine when the project is fully built and everything is running within a single servlet container.  However, when you try to run "ng serve" (with the built project running at the same time to provide back end services), things get more complicated.  Session state is lost on the front end and you have to deal with cross origin issues as well.  To support this, several cross origin supporting changes had to made and the session is maintained by utilizing header tokens with Spring Session. 

## What This Project Demonstrates
* Angular (with Material)
* Spring Boot
* Maven build with Angular wrapped into a Spring Boot application
* Other stuff

## Source Structure

Source code between the Spring REST back end and Angular front end is aligned on the `src` folder.  Typically, it would probably be better to separate the two into separate Maven modules.  The choice to not to do this was just personal preference for this particular project.

## Running in Development

To start the full application: 
1. Copy the development application.properties file into the same folder as the build jar.
2. Run the jar: `java -jar pmdb-angular-x.x.x-SNAPSHOT.jar`
3. In the browser, go to: http://localhost:8080/pmdb/

To work on the front end:
1. Start the full application (as noted above in steps 1 and 2).  In this case, the full application is only started to provide the back end services.
2. In the root folder, run ng serve: `ng serve --base-href /pmdb/`
3. In the browser, go to: http://localhost:4200/pmdb/

One problem remains to be addressed to fully support front-end development with ng serve.  Currently mutating requests (e.g. POSTs) from the separate front-end will fail due to a CSRF issue.  As currently configured, when using ng serve, unlike the production build that uses relative URLs, the environment for development uses an absolute URL for the back-end services (http://localhost:8080/pmdb/).  However, the Angular interceptor for HttpClient will not include the CSRF token with absolute URLs.  A workaround for this will be required to support mutating requests in development; either a way to configure Angular to include the token on absolute URLs in the development environment, or providing a way to disable CSRF on the back end for development environment.