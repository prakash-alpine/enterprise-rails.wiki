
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


1. Higher productivity through parallel development
2. Faster iterations due to less inter-dependent code modules
3. Better quality by having a highly cohesive code structure
4. More comprehensible and maintainable code base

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

Following system components come packaged with SaaS-Rails framework.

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
 

#### Data Security
Due to the public and shared nature of SaaS application, data security is of paramount importance. 
In today's environment where data theft is a daily occurrence, protecting customers' PII (Personally 
Identifialbe Information) must be a top priority for any SaaS application.

##### Securing data at rest
Any sensitive/private data about customers (credit card numbers, email addresses, phone numbers, SSN, birhdays, etc.)
must be stored using strong encryption mechanism that guarantees the integrity and safety of customer data in
the event of theft. This applies to data stored on disk (files), database tables and in memory (cache). 

There are two basic techniques for encrypting information: symmetric encryption (also called secret key encryption) and asymmetric encryption (also called public key encryption.)

###### Symmetric Encryption
Symmetric encryption uses the identical key to both encrypt and decrypt the data.  
Symmetric key algorithms are much faster computationally than asymmetric algorithms as the 
encryption process is less complicated.  The length of the key size is critical for the strength 
of the security.  NIST has recommendations on how long a key should be– in general, 160-512 bits.   

SaaS-Rails comes packaged with symmetric encryption using a industry standard [symmetric-encryption](https://github.com/rocketjob/symmetric-encryption) gem.   

###### Assymetric Encryption
Asymmetric encryption uses two related keys (public and private) for data encryption and decryption, 
and takes away the security risk of key sharing.  The private key is never exposed.  
A message that is encrypted by using the public key can only be decrypted by applying 
the same algorithm and using the matching private key.   Likewise, a message that is 
encrypted by using the private key can only be decrypted by using the matching public key.

We plan to support asymmetric encryption in near future.

#### Job Scheduling
Most SaaS applications need to run background (asynchronous) tasks such as indexing search, backup data, 
send email reminders, etc. There are many solutions to pick from (open-source as well as commercial). 

SaaS Rails has a built-in solution for job scheduling based on a popular Sidekiq gem integrated with 
Clockwork for easy configuration and Redis for performance and scalability.

#### Queuing
Queuing provides a way of scheduling the background tasks based various criteria such as priority, time of
delivery, retries, etc.  

SaaS Rails framework has integrated queuing solution that allows developers to easily configure and implement 
any kind of tasks that require delayed execution.

#### Search Engine
Search is an integral part of any SaaS application. Allowing users to quickly search for
contextual information within your application can greatly improve the usability. You also need to ensure 
that your search solution complies with the security and privacy requirements. 

SaaS Rails framework comes with an integrated solution for search based on Apache's Solr search engine. 
It allows you to easily configure search indexes and query parameters for active record objects. It 
is also integrated with an optional caching component to improve the search performance.  

#### Administration
SaaS applications need to have tools for the configuration, operation, administration and management to ensure high availability,
performance, reliability and security of applications and data. 

SaaS-Rails framework intends to provide a full-fledged administration console to administer and manage 
all aspects of SaaS platform.

Stay tuned.

#### Logging & Auditing
In a public/shared SaaS environment, it is of utmost importance that you keep track of user and system 
activities with proper logging and auditing. Having a well thought out logging/auditing allows you to 
analyze the log data for performance, application/feature usage trends, security analysis and more.
 
SaaS-Rails framework provides an enhanced logging/auditing features above and beyond basic rails logs:

1. Standardized log format suitable of downstream analysis by xxxx, xxxx 
2. Automatic rolling log files
3. Automatic archiving of log files
4. Automatic cleanup of log files






