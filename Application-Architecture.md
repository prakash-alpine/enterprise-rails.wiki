
# Monolithic vs. Modular Architecture

The open nature of Ruby programming language and ease of adding/modifying Rails core middleware provides endless
opportunities to architect your system and organize your code in many different ways.

In most organizations the product and code base grows organically over time. If you are an agile shop, you most
likely built a MVP and applied agile methodology to iteratively develop your product using TDD, BDD or other
such methods. Ruby-On-Rails is ideally suited for this kind of rapid, iterative, fast-paced development environment.
One drawback of this methodology is that over a longer period (1 year+) you will end up with a large 
monolithic codebase that is poorly designed an unmaintainable. The agile steps development, test and deploy 
starts to take longer. Code refactoring and bug fixing becomes more and more difficult. 

In essence the [cohesiveness index](https://en.wikipedia.org/wiki/Cohesion_(computer_science)) of your code start dropping quickly.  

The alternative is to adopt a modular architecture consisting of loosely coupled components that can be developed, 
tested and deployed independently, often in parallel by different teams. These components encapsulate specific 
system or application functionality, are self-contained and provide clear separation of concerns across the 
architecture. There are several benefits of using a component based architecture:


1. xxx
2. xxx
3. ...

Ruby-On-Rails has long been using the component architecture in form of gems, plugins and engines. A typical Rails
application uses a fair amount of reusable gems and plugins. But most application developer do not think of 
coding their applications as a collection of gems or plugins.
 
There is no reason why we can't architect applications using 

I came across this idea first from a blog post [Component Based Rails Architecture](http://cbra.info)
by [Stephen Hageman](http://github.com/shageman) of Pivotal Labs. I expanded upon his idea to create the 
component architecture of SaaS Rails.

Following diagram depicts the component architecture of SaaS Rails application:

[[images/enterprise_rails.png]]

There are two categories of components as shown in the diagram above. The system components are the 
reusable components that provide common services such as authentication,, authorization,  data security, 
job scheduling, queuing, multi-tenancy, etc. that is needed for any SaaS application.  The application
components are the components that implement the business logic of your application. These are the 
components that application developers will write using the guidelines and specifications provided in
this documents.

### System Components


#### Authentication
Any SaaS application requires to authenticate its users. Most common authentication methods 
include username/password, authentication via social media applications (Facebook, Google, Twitter, LinekedIn, etc.),
Authentication using OAuth/OpenId protocols, etc.

SaaS Rails framework has built-in these common authentication patterns in a component based on a popular Devise engine. 
Sample application code is provided for you to configure/customize it for your application.
 
Please see the code on GitHub at https://github.com/prakash-alpine/enterprise-rails/tree/master/components/authentication


#### Authorization
Likewise any SaaS application will need a fine-grain control over who can access what feature/data/objects within
an application. There are numerous solutions ranging from gems like CanCan and Pundit to SaaS solutions such as
[Okta](http://www.okta.com) to implement access control in your application.

SaaS Rails framework has built-in a complete authorization component that allows you to configure the access
control in your application down to the database row (ActiveRecord object) level. Using the accompanied 
admin console, you can define roles, groups, objects, scopes & permissions for your application. You can also
integrate this component with an external LDAP based authorization system.

Following is a database schema of the authorization component:

[[images/authrization_database.png]]
 

#### Data Security
Due to the public and shared nature of SaaS application, data security is of paramount importance. 
In today's environment where data theft is so commonplace, protecting customes' PII (Personally 
Identifialbe Informatio) must be a top priority for any SaaS application.

##### Securing data at rest
Any sensitive/private data about customers (credit card numbers, email addresses, phone numbers, SSN, birhdays, etc.)
must be stored using strong encryption mechanism that gaurntees the integrity and saftey of customer data in
the event of theft. This applies to data stored on disk (files), databases and in memory (cache). 

There are two primary methods of encrypting data at-rest. 

###### Symmetric Encryption

###### Assymetric Encryption

##### Securing data in fligt



#### Job Scheduling


#### Queuing


#### Search Engine


#### Workflow Manager


#### Administration


#### Logging & Auditing




