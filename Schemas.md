Schemas
=======
Schemas are the base to `'mapping'` an entity or object into a backend database, similar to create a table structure in SQL systems. The base for an entity or object (the minimal unity) is the attribute or field, each entity or object has many attributes than can be stored into the whole object, the main characteristic is that each attribute is defined with a set of tools that can define its behaviour in the core and backend system.

Schemas are defined with an XML with a specific structure that the core can parse and store, versioning your entity or object.

When the Schema is uploaded it also translates the entity or object to a RESTful API, so the entity or object can be created, updated or fetched with a specific endpoint defined also in the schema, this is useful because a client can connect and implement this methods instead using the `'RAW'` API exposed by The Hover and have a plus: all data is passed for a serie of validations, so the consistency of each field or attribute is guaranteed by the core instead of implement outside of the box.

Attributes
==========
Attributes or fields are the minimal unit of an entity or object, and in a schema you can define its behaviour before reach the durability into the backend database.

Each attribute can contain:

- [x] **`name`**: the name of your attribute, this define how your attribute is written in backend database, must start with `'_'`.
- [x] **`required`**: if attribute is required or not when creating the entity.
- [x] **`datatype`**: the datatype of your attribute, the options are: ```boolean, integer or string```.
- [x] **`indexed`**: if attribute is searchable using `THQL`.
- [x] **`length`***: the length of your attribute, must be expressed as an integer value even for integer datatype.
- [x] **`validation`**: optional, a valid regex to run against the attribute value before write or update in backend database.
- [x] **`default`**: optional, if the attribute has a default value when not provided.

