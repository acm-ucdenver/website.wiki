[HOME](https://github.com/amc-ucdenver/website/wiki)


##Directory Structure
The following shows each directory of the project and a short description of what can be found in that directory.
####website/
---
```
{base dir}
```
index.html, the only truly static page location on the site
```
app/
```
directory houses the angular core app module for the site 
and routes.js, which uses ngRoute and ngView to aggregate views into the
base site page index.html
```
app/components
```
each subdirectory of components is a different "page" view to load into index.html.
the associated view (shares the name of the directory), controller, service, and any
templates are stored in the same subdirectory
```
app/shared
```
any shared components are here, such as the nav bar, which exists independently of
the dynamic view components.

```
assets/css
```

site css file(s)

```
assets/img
```

site image files

```
assets/js
```

any additional javascript files that are not associated with angular

```
assets/lib
```

any libraries added such as jquery, twitter bootstrap, font libraries, graphing, animations, etc.

---
reference for our directory structure:
https://scotch.io/tutorials/angularjs-best-practices-directory-structure

description about what the angular directive ngRoute does:
https://docs.angularjs.org/api/ngRoute/service/$route

---

####server/
```
{base dir}
```
Contains server.js (which is executed with node to run the server) and package.json (which tells npm what packages the project needs)

```
app/models
```
Contains all the mongoose schemas
