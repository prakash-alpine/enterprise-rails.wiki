


## Coding Convention

### [rails_best_practices](https://github.com/railsbp/rails_best_practices) 

rails_best_practices is code metric tool that analyzes rails code to check against rails recommended coding guidelines and best practices.
It is an excellent tool during development to prevent performance and security related issues early in the product life cycle.
 
* http://rails-bestpractices.com
* http://railsbp.com

## Static Code Analysis


Static Code Analysis (also known as Source Code Analysis) is usually performed as part of a Code Review and is carried out at the Implementation phase of a 
Security Development Lifecycle (SDL)of a enterprise application. Static Code Analysis commonly refers to the running of Static Code Analysis tools that attempt to highlight 
possible vulnerabilities within 'static' (non-running) source code by using techniques such as Taint Analysis and Data Flow Analysis.

Ideally, such tools would automatically find security flaws with a high degree of confidence that what is found is indeed a flaw. 
However, this is beyond the state of the art for many types of application security flaws. Thus, such tools frequently 
serve as aids for an analyst to help them zero in on security relevant portions of code so they can find flaws more efficiently, 
rather than a tool that simply finds flaws automatically.

### Using Brakeman during development and testing
Brakeman is a static code analysis tool specifically designed for Ruby-On-Rails application.  Unlike many web security scanners, 
Brakeman looks at the source code of your application. This means you do not need to set up your whole application stack to use it.
Once Brakeman scans the application code, it produces a report of all security issues it has found.

For more information see: http://brakemanscanner.org/docs/introduction/

##### Installing Brakeman
To install brakeman add brakeman gem to your Gemfile with development and test scope

```ruby
group :development, :test do
    gem 'brakeman'
end
```

Follow the instructions on http://brakemanscanner.org/docs/install/ for properly installing brakeman.

##### Running Brakeman

The simplest way to get started with Brakeman is to just run it with no options in the root directory of your Rails application.

```ruby
$ brakeman
```

This will scan the application in the current directory and output a report to the command line

For more runtime options see http://brakemanscanner.org/docs/options/

### Code Climate

[Code Climate](https://codeclimate.com/) is a SaaS service for automated code review that is tightly integrated with Github, Bitbucket, etc. 
It analyzes every commit, branch and pull request to ensure that your code is always free of security vulnrabilities. Tools 
like this can be integrated into your Agile/continuous integration life cycle.

For more information on Code Climate see https://codeclimate.com/


  
### Resources
Following are selected websites, blog posts, etc. that are highly recommended for writing clean and efficient ruby+rails code.

1. https://github.com/bbatsov/rails-style-guide
2. https://github.com/bbatsov/ruby-style-guide
3. http://rails-bestpractices.com/
4. https://infinum.co/the-capsized-eight/articles/top-8-tools-for-ruby-on-rails-code-optimization-and-cleanup





                                                                                              
                                                                              

