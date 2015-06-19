iOS App Using Firebase/Parse
========================
I decided to make the same iOS app to test out the ease of use of both Firebase and Parse. The apps tests out retrieving, adding, editing, and deleting data from the database as well as upload images from their respective database.

###Firebase
* Pros
    1. Really easy to use
    2. super fast on database calls
    3. uses standard data types (NSArray, NSDictionary, etc)
* Cons
    1. Poor image support. I have to encode images myself
    2. No tables, just a JSON file of all your data (i.e. can't have anything too complicated for your database)

###Parse
* Pros
    1. A lot of documentation and examples
    2. Has better image support
    3. A lot of options to make things asynchronous
* Cons
    1. Doesn't use standard data types (PFObjects and PFQuerys)
    2. A lot of options to make things asynchronous (it's both a pro and a con)

###Free Account Plan
|          | Database Storage | File Storage | Database Transfer | File Transfer |
|----------|------------------|--------------|-------------------|---------------|
| Firebase | 100 MB           | 1 GB         | 5 GB              | 100 GB        |
| Parse    | 20 GB            | 20 GB        |                   | 2 TB          |

###Overall
For simple apps, I think Firebase is the way to go. But if you need to have users or a more complicated database then you should use Parse. 
