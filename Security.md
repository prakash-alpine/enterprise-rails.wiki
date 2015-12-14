

## Data Security

Protecting user's identity is one of the most fundamental requirement of a cloud based applications. 
If your application deals with any kind of on-line payment processing it is critical that you secure 
your customer's PII (Personally Indetifiable Information) to comply with the 
[PCI DSS](https://www.pcicomplianceguide.org) standards.

### Data Encryption

In order to protect customer's PII data, you need to ensure that the data in encrypted whilst inflight and at rest.
Amongst many other requirements all PII data, passwords, secret keys in configuration files also have to be encrypted
with strong encryption algorithm. For Rails applications we will be using an excellent gem called ```symmetric-encryption```
to encrypt/decrypt database attributes, database passwords, secret keys and any other sensitive information. 

Symmetric Encryption helps achieve compliance by supporting encryption of data in a simple and consistent way.
Symmetric Encryption uses OpenSSL to encrypt and decrypt data, and can therefore expose all the encryption algorithms supported by OpenSSL.

To learn more about ```symmetric-encryption```, please see https://github.com/rocketjob/symmetric-encryption

To install ```symmetric-encryption``` add following line to your Gemfile

```ruby
gem 'symmetric-encryption'

bundle install

# Generate configuration file for symmetric encryption

rails generate symmetric_encryption:config <dir to store keys>

# Generate secret keys for development/test/production environments

rails generate symmetric_encryption:new_keys <environment>

```
Please read full instructions on options for setting up ```asymmetric-encryption``` at http://rocketjob.github.io/symmetric-encryption/

Once plugin is configured, you can start using encrypting database columns with ActiveRecord models.

Please see [fdfdfdf] for examples. 


### References







