## Authentication
It provides a flexible framework for user management that aims to handle common tasks such as user registration and password retrieval, a complete security system for your web application.

Features include:
- Users can be stored via Doctrine ORM
- Registration support, with an optional confirmation per email
- Password reset support
- Unit tested

## ORM ready

The bacon manager uses Doctrine as it's Object-relational mapper (ORM), one of its key features is the option to write database queries in a proprietary object oriented SQL dialect called Doctrine Query Language (DQL), inspired by Hibernates HQL. 

It provides Extremely flexible and powerful object-mapping and query features, support for both high-level and low-level database programming for all your use-cases and abstract communication with databases.   

## Follows coding standarts

The manager runs some tests on the committed code. If the tests fail, you won't be able to commit your changes. This will not only improve your codebase, it will also teach your co-workers to write better code following the best practices you've determined as a tea.m

It follows the standards defined in the PSR-0, PSR-1 and PSR-2 documents by default.

## Translatable 
Content/Structure translation based on locale 

## CRUD Generator
With a few answers, the manager generates CRUD Controllers and Views for your entity of choice.

## REST ready

With a few lines of configuration, it provides various tools to rapidly develop RESTful API's & applications like: 
- A View layer to enable output and format agnostic Controllers
- A custom route loader to generate url's following REST conventions.
- Accept header format negotiation including handling for custom mime types
- RESTful decoding of HTTP request body and Accept headers
- Exception controller for sending appropriate HTTP status codes
