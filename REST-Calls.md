

##REST Calls
These are the different calls you will be able to call to the server and the functionality you can expect in return. Any items with an asterisk(*) next to them have not yet been implemented.

###Events
```
*GET /events
```
Returns an array of all events in the database

```
*GET /events/{event-id}
```
Returns a single event linked to the specified id

```
*POST /events
```
Create a new event.

```
*PUSH /events/{event-id}
```
Update an already existing event.

```
*DELETE /events/{event-id}
```
Delete an already existing event.

###Articles/Announcements
```
*GET /articles
```
Get's an array of all articles in the database.

```
*GET /articles/{article-id}
```
Returns the details of an article linked to the specified id

```
*POST /articles
```
Creates a new article on the server

```
*PUSH /articles/{article-id}
```
Updates an already existing article.

```
*DELETE /articles/{article-id}
```
Deletes the article linked to the specified id

###Jobs
```
*GET /jobs
```
Get's an array of all jobs in the database.

```
*GET /jobs/{job-id}
```
Returns the details of job posting linked to the specified id

```
*POST /jobs/
```
Creates a new job posting on the server

```
*PUSH /jobs/{job}
```
Updates an already existing job posting.

```
*DELETE /jobs/{job-id}
```
Deletes job posting linked to the specified id

###Officer
```
*GET /officers
```
Returns an array of all officers in the database

```
*GET /officers/{officer-id}
```
Returns a single officer linked to the specified id

```
*POST /officers
```
Create a new officer.

```
*PUSH /officers/{officer-id}
```
Update an already existing officer.

```
*DELETE /officers/{officer-id}
```
Delete an already existing officer.

###Event Prototype
```
*GET /event_protos
```
Returns an array of all event prototypes in the database

```
*GET /event_protos/{event_proto-id}
```
Returns a single event prototype linked to the specified id

```
*POST /event_protos
```
Create a new event prototype.

```
*PUSH /event_protos/{event_proto-id}
```
Update an already existing event prototype.

```
*DELETE /event_protos/{event_proto-id}
```
Delete an already existing event prototype.

###Company Contributors
```
*GET /companies
```
Returns an array of all companies in the database

```
*GET /companies/{company-id}
```
Returns a single company linked to the specified id

```
*POST /companies
```
Create a new company.

```
*PUSH /companies/{company-id}
```
Update an already existing company.

```
*DELETE /companies/{company-id}
```
Delete an already existing company.