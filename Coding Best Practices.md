

## Static Code Analysis

Static Code Analysis (also known as Source Code Analysis) is usually performed as part of a Code Review and is carried out at the Implementation phase of a 
Security Development Lifecycle (SDL)of a enterprise application. Static Code Analysis commonly refers to the running of Static Code Analysis tools that attempt to highlight 
possible vulnerabilities within 'static' (non-running) source code by using techniques such as Taint Analysis and Data Flow Analysis.

Ideally, such tools would automatically find security flaws with a high degree of confidence that what is found is indeed a flaw. 
However, this is beyond the state of the art for many types of application security flaws. Thus, such tools frequently 
serve as aids for an analyst to help them zero in on security relevant portions of code so they can find flaws more efficiently, 
rather than a tool that simply finds flaws automatically.

### Brakeman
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



                                                                                              
                                                                              

