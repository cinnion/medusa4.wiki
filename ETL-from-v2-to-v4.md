# Overview
This document discusses the process of migrating from Medusa v2 to Medusa v4, specifically the process of extracting, transforming and loading the data from a v2 database to a v4 database.

## Why the ETL.
There will need to be some processing of data to go from Medusa v2 to Medusa v4. This processing includes:

1. Updating class names in MedusaConfig in the chapter.selection item, changing 'App\\Chapter' to 'App\\Models\\Chapter'
2. Removing old migrations which we will no longer have.  This is akin to the process of [Squashing Migrations](https://laravel.com/docs/12.x/migrations#squashing-migrations), since we will be re-generating the schema, likely with schema validation, before loading the data.

## Possible techniques

There are several ways this data can be done, including:

1. Dump and restore into a new database with new migrations already run.

  Pros: 
     - Relatively quick

  Cons: 
    - Does not address changing the data in MedusaConfig. 

2. Dump the data into special seeders using special models which are on a special branch to produce seeders which are then run.

  Pros: 
    - Probably the most robust, since it produces files which can be edited for most of the collections.
    - Does not affect development test environment.
  Cons: 
    - The AuditLog, Reports and Users models contain so much data that data must be chunked, producing multiple seeders for each of these collections.

3. Leverage migrations.

  Pros:
    - Automatically happens.
  Cons:
    - Pollutes the migration table and affects development testing environments.
