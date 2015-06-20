THQL - The Hover Query Language
===============================
With THQL you can query (search) over your stored and indexed objects into your database segment.
THQL has many features to satisfy the most common search cases in a common system.

In difference to other QL (Query Languages), THQL uses a specific syntax and commands to retrieve data.
The Hover can interpret your query from a single line of code as in SQL SELECT, 
but without specifiying the SELECT and FROM on the same query, just over your entity.

Let's do it!


Simple Querying
---------------
For example, in our database we saved our object whit name, lastname and also a custom parameter called _box_id,
Then our object looks like this:

	{ name:        "Allison",
          lastname:    "Mosshart",
          _box_id:     "1AB456",
          _years:      40,
          _company_id: '1abcb718ajcnakaks819' }

Now, how we can search all objects with 'Allison' in the field name?, simple, in the search API use THQL:

	...&thql=WHERE name=Allison

THQL uses AND, OR, NOT condition to satisfy logic operators, for example, search the objects with name 'Allison'
or with name 'Jack' but NOT name 'Meg':

	...&thql=WHERE name=Allison OR name=Jack NOT name=Meg

Wildcard
--------
You can use the wildcard * to match everything after or before a string comparison, example, search the objects that name starts with 'Jac' like 'Jack', 'Jackie':

	...&thql=WHERE name=Jac*

Ranges
------
You can use ranges on fields that are numeric fields, for example, search the objects with years mayor than 30 and
minor than 50:

	...&thql=WHERE years<50 AND years>30

NOTE: Ranges must be set with mayor and minor, for that purpose use wildcard * if one of limits are not provided, example, search years only mayor to 50:

	...&thql=WHERE years<* AND years>50

Grouping
--------
When you perform a complex search maybe grouping data could be useful, example, search the objects with name 'Allison' or Jack and box_id that starts with 'ABC':

	...$thql=WHERE (name=Allison OR name=Jack) AND box_id=ABC*

Grouped data are enclosed into parentheses ( ). THQL only allows one group at time, no group into group

Included Fields
---------------
Included fields is a feature of THQL to retrieve specific fields of a object in a search, example, search the objects with name 'Allison' and include on each result the years:

	...&thql=WHERE name=Allison INCLUDE years

NOTE: For more include fiels, just separate with ',' delimiter

Parent Fields
-------------
When you create your object, any of your custom fields could have an id of another object inside (like a link), then in your search you want to know the parent object fields, example, search the objects with name 'Allison' and include on each result the years, also retrieve the name of the company that belongs the object:

	...&thql=WHERE name=Allison INCLUDE years PARENT_FIELDS company_id

NOTE:    For more parent fields, just separata with '.' delimiter
CAUTION: THQL just retrieve parent fields from the actual object, just for one level
	
Then on each object you can extract the tag 'company_id_obj' that is the object representing the company,
similar to make a GET request.


Later versions
--------------
In later versions we can implement date in the indexed objects.         
