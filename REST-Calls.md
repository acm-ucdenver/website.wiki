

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

