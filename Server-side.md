# Server side development

## Web tier

Here is an area where I don't have any initial preferences. Just some ideas for possible tools/platforms that we could use. I think I will let <<user otamarai>> make the final call on this one.

* [Sinatra](http://www.sinatrarb.com/) (Ruby)
* Python (straight up or with [Bottle](https://github.com/defnull/bottle), [Pyroxide](http://pyroxide.org/) or something else from [this list of frameworks](http://wiki.python.org/moin/WebFrameworks))
* PHP (using my existing echo! library or some other lib, maybe with MVC support)
* node.js (with DBSlayer)
* Something a bit more exotic: Scala, Clojure, etc.

We can discuss the pros and cons of various options here. But essentially it would be nice to have something reasonably full featured, but not so much that we don't need to get our hands dirty. Some pre-existing components features of whatever we choose would hopefully have:

* Some level of ORM abilities (with MySQL support)
* Front-end controller support (URL based dispatching at the very least)
* HTTP/HTML convenience functions/capabilities either in the platform or the tool.

## Data tier

We will be using MySQL unless we determine that an OODB would be better. At the moment the MySQL option seems likely.