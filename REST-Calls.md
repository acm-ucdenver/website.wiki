

##REST Calls
These are the different calls you will be able to call to the server and the functionality you can expect in return. Any items with an asterisk(*) next to them have not yet been implemented.

###Events
```
*GET /event/
```
Returns an array of all events in the database

```
*GET /event/{event-id}
```
Returns a single event linked to the specified id

```
*POST /event/
```
Create a new event.

```
*PUSH /event/{event-id}
```
Update an already existing event.

```
*DELETE /event/{event-id}
```
Delete an already existing event.

###Articles/Announcements
```
*GET /article/
```
Get's an array of all articles in the database.

```
*GET /article/{article-id}
```
Returns the details of an article linked to the specified id

```
*POST /article/
```
Creates a new article on the server

```
*PUSH /article/{article-id}
```
Updates an already existing article.

```
*DELETE /article/{article-id}
```
Deletes the article linked to the specified id

###Jobs
```
*GET /job/
```
Get's an array of all jobs in the database.

```
*GET /job/{job-id}
```
Returns the details of job posting linked to the specified id

```
*POST /job/
```
Creates a new job posting on the server

```
*PUSH /job/{job}
```
Updates an already existing job posting.

```
*DELETE /job/{job-id}
```
Deletes job posting linked to the specified id

###Officer
```
*GET /officer/
```
Returns an array of all officers in the database

```
*GET /officer/{officer-id}
```
Returns a single officer linked to the specified id

```
*POST /officer/
```
Create a new officer.

```
*PUSH /officer/{officer-id}
```
Update an already existing officer.

```
*DELETE /officer/{officer-id}
```
Delete an already existing officer.

###Event Prototype
```
*GET /event_proto/
```
Returns an array of all event prototypes in the database

```
*GET /event_proto/{event_proto-id}
```
Returns a single event prototype linked to the specified id

```
*POST /event_proto/
```
Create a new event prototype.

```
*PUSH /event_proto/{event_proto-id}
```
Update an already existing event prototype.

```
*DELETE /event_proto/{event_proto-id}
```
Delete an already existing event prototype.

###Company Contributors
```
*GET /company/
```
Returns an array of all companies in the database

```
*GET /company/{company-id}
```
Returns a single company linked to the specified id

```
*POST /company/
```
Create a new company.

```
*PUSH /company/{company-id}
```
Update an already existing company.

```
*DELETE /company/{company-id}
```
Delete an already existing company.