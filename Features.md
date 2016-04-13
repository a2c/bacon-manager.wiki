## Based on Symfony

Symfony is a PHP full-stack web framework. It is written with speed and flexibility in mind. It allows developers to build better and easy to maintain websites with PHP. Symfony is an open source, community-driven project. 

## Docker ready

Docker gives developers the freedom to define environments, and create and deploy apps faster and easier, and flexibility for IT ops to quickly respond to change.

Docker containers wrap up a piece of software in a complete filesystem that contains everything it needs to run: code, runtime, system tools, system libraries – anything you can install on a server. This guarantees that it will always run the same, regardless of the environment it is running in. 

*The Docker usage is optional but advised.* 

## Integrated with the Admin LTE Template

[AdminLTE](https://almsaeedstudio.com/themes/AdminLTE/documentation/index.html) is a popular open source WebApp template for admin dashboards and control panels. It is a responsive HTML template that is based on the CSS framework Bootstrap 3. It utilizes all of the Bootstrap components in its design and re-styles many commonly used plugins to create a consistent design that can be used as a user interface for backend applications. 

AdminLTE is based on a modular design, which allows it to be easily customized and built upon. This documentation will guide you through installing the template and exploring the various components that are bundled with the template. 

## Authentication

It provides a flexible user management system that aims to handle common tasks such as user registration and password retrieval, a complete security system for your web application.

Features include:
- Users can be stored via Doctrine ORM
- Registration support, with an optional confirmation per email
- Password reset support
- Unit tested

## ORM ready

The bacon manager uses Doctrine as it's Object-relational mapper (ORM), one of its key features is the option to write database queries in a proprietary object oriented SQL dialect called Doctrine Query Language (DQL), inspired by Hibernates HQL. 

It provides Extremely flexible and powerful object-mapping and query features, support for both high-level and low-level database programming for all your use-cases and abstract communication with databases.   

## Twig Templating engine

Twig is a modern template engine for PHP. It compiles templates down to plain optimized PHP code. 

Twig has a sandbox mode to evaluate untrusted template code. This allows Twig to be used as a template language for applications where users may modify the template design. 

It's powered by a flexible lexer and parser. This allows the developer to define its own custom tags and filters, and create its own DSL.

## Follows coding standarts

The manager runs some tests on the committed code. If the tests fail, you won't be able to commit your changes. This will not only improve your codebase, it will also teach your co-workers to write better code following the best practices you've determined as a tea.m

It follows the standards defined in the PSR-1, PSR-2 and PSR-4 documents by default.

## Backend Dependency managed with Composer 

Composer manages packages on a per-project basis, installing them in a directory (vendor by default) inside your project. By default it does not install anything globally. Thus, it is a dependency manager. It does however support a "global" project for convenience via the global command. This idea is not new and Composer is strongly inspired by node's npm and ruby's bundler.

See the [Basic usage](https://getcomposer.org/doc/01-basic-usage.md) for more details.

## Frontend Dependency managed with Bower

Bower can manage components that contain HTML, CSS, JavaScript, fonts or even image files. Bower doesn’t concatenate or minify code or do anything else - it just installs the right versions of the packages you need and their dependencies.

## Frontend Scripts optimization with gulp

Gulp is a tool that helps you out with several tasks when it comes to web development. It's often used to do front end tasks like:
- Spinning up a web server
- Reloading the browser automatically whenever a file is saved
- Using preprocessors like Sass or LESS
- Optimizing assets like CSS, JavaScript, and images

## Logs by default

Symfony uses Monolog as its default logging interface. Monolog can send your logs to files, sockets, inboxes, databases and various web services. It implements the [PSR-3](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-3-logger-interface.md) interface.

## PHPUnit for Test driven development

PHPUnit is a TDD testing framework for PHP. It is an instance of the xUnit architecture for unit testing frameworks. 

Test-driven development (TDD) is a software development process that relies on the repetition of a very short development cycle: first the developer writes an (initially failing) automated test case that defines a desired improvement or new function, then produces the minimum amount of code to pass that test, and finally refactors the new code to acceptable standards. 

Programmers also apply the concept to improving and debugging legacy code developed with older techniques.

## Easy deployed with Deployer

Deployer is packed with time-saving features and optimisations, best for performance and development.
Create your own deployment script based on our modular blocks called "recipes". You can find common recipes here and 3rd party ones here. It has a very clean and well tested code. The repository is watched by many code quality tools, and every pull request is also checked by QA tools.

Rollback if something is wrong, a simple rollback to the previous release is possible. Prepare codebase, warm cache, do other stuff, and then deploy them with symlinks! Deployer can run tasks in parallel, no other extension is required! It keeps consistency between servers, even in parallel mode! If one task fails, subsequent tasks will not be executed on all servers.

## Fake data for tests

Faker is a PHP library that generates fake data for you. Whether you need to bootstrap your database, create good-looking XML documents, fill-in your persistence to stress test it, or anonymize data taken from a production service, Faker is for you.

## Swift Mailer

Free Feature-rich PHP Mailer,  offering a flexible and elegant object-oriented approach to sending emails with a multitude of features:

- Support servers that require username & password and/or encryption
- Protect from header injection attacks without stripping request data content
- Send MIME compliant HTML/multipart emails
- Handle large attachments and inline/embedded images with low memory use

## Translatable 

Manage the manager/content languages, with complete CRUD and a change language route already done.

## CRUD Generator

The bacon:doctrine:crdu command generates a basic controller for a given entity located in a given bundle. This controller allows to perform the five basic operations on a model:
- Listing all records.
- Showing one given record identified by its primary key.
- Creating a new record.
- Editing an existing record.
- Deleting an existing record.

By default, the command is run in the interactive mode and asks questions to determine the entity name, the route prefix or whether or not to generate write actions:

## Optional Features

### Rest generator

The manager provides a [REST generator](https://github.com/a2c/bacon-manager/wiki/Rest) and various tools to rapidly develop RESTful API's & applications. 
Features include:

- A View layer to enable output and format agnostic Controllers
- A custom route loader to generate url's following REST conventions
- Accept header format negotiation including handling for custom mime types
- RESTful decoding of HTTP request body and Accept headers
- Exception controller for sending appropriate HTTP status codes

### Object Oriented Menus

The [Bacon Menu bundle](https://github.com/a2c/BaconMenuBundle) is Object Oriented menus for your Symfony project.

### RD Station API integration with bundle

RD Station is a Digital Marketing software made to help you generate leads and sales. Tools it offers:
- Marketing automation 
- Landing Pages and Lead creation
- Email Marketing
- SEO optimization
- Social Media
- Contact Manager and Lead Scoring
- Lead monitoring
- Planning and analysis