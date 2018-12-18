# CodKep introduction

## What is CodKep

CodKep is a lightweight web framework written in [PHP](http://php.net/). It heavy inspired by the Api of Drupal CMS (version 7). It tries to be as robust as Drupal when coding without the bloatness of GUI. Although the using of the Api is sometimes similar to Drupal the CodKep does not contains or use any codes from Drupal, it' build on fully own codebase. (Written from scratch) 

CodKep is designed to build very database active sites where the design is not the primary goal, but the other side lots of database functions forms and queries are used. To achieve this the CodKep have rich set of form generation api.

**Design directives of CodKep**

* Try to be simple and fast.
* Be portable. Easy moving from one server to another, from development site to live, etc.
* Modular build. The modules can extend or change the site behavior by "hooks".
    * The site builder can do their modifications by own modules.
    * Many of the main modules are detachable. (Even the SQL!)
* Does not store anything site structure info and site settings in SQL.
    * Test, live and development site settings/configurations can easily maintained by GIT or other version control system, because all webmaster settings is stored in files.
    * The database is only used for site contents or user settings.
    * Sql schema info are also stored in files. The framework can check the current database schema and fix the changes.
* Be secure. All parameters which came from the user side are strictly checked by the framework
* Rapid automatized building of forms and queries of various element types.
* Rich set of debugging tools
* Try to use minimal set of third party apps/libs to minimize dependencies
* Easy upgrade by design. The framework and the site data are stored separated places.

## The main chapters of the documentation

The full documentation is available on [http://hyperprog.com/codkep/doc/index.html](http://hyperprog.com/codkep/doc/index.html) or on your local web server after the base installation of codkep. **The documentation on hyperprog.com can be very outdated. After installing use the local "doc/codkep" url to reach the newest available documentation.**

**Chapters:**
* Installing CodKep
* Directories/Site configuration
* Modules
* Hook system
* Locations/Routes/Urls
* Parameters/Security checks
* Style and javascript and headers modifications
* Menus
* Themes
* Ajax framework
* Sql module
* User module
* Html table and Form generation framework
* Autoformatted sql queries
* Excel xml document generator
* Nodes
* Files (Upload/Store/Read/Delete)
* Pages editable with CKeditor
* Debugging/coding helpers

### Author, License

The CodKep is written by Péter Deák (hyper80 at gmail.com) under GPLv2 license. 