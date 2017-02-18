## Pointer to Schema Location and Objects

**Applying the following design patter**:

* https://github.com/decentralized-identity/hubs/blob/master/explainer.md
* /.well-known/identity/:id/collections/schema.org:Event ➜ http://schema.org/Event   
* /.well-known/identity/:id/collections/hl7.org:Device ➜ https://www.hl7.org/fhir/device.html   
* /.well-known/identity/:id/collections/schema.org:Photograph ➜ http://schema.org/Photograph   

##  Develop example relevant files for signing pointing to the following legal schemas:

### Government Permits

**Government Permits to Perform Music on Streets of Cambridge:**

* /.well-known/identity/:id/collections/hl7.org:GovernmentPermit ➜ http://code.cambridgema.gov/12.16.170/  


### Contracts?
* /.well-known/identity/:id/collections/schema.org/LoanOrCredit ➜  https://www.oasis-open.org/committees/download.php/23987/legalxml-econ-specification-1.0.html (must be refactored to JSON) 

## Other Relevant Schema,org Refs


* [schema.org/docs/tree.jsonld](http://schema.org/docs/tree.jsonld)

* [GovernmentPermit - schema.org](http://schema.org/GovernmentPermit)

* [PropertyValueSpecification - schema.org](http://schema.org/PropertyValueSpecification)

* [Property - meta.schema.org](http://meta.schema.org/Property)

* [LoanOrCredit - schema.org](http://schema.org/LoanOrCredit)

* [OwnershipInfo - schema.org](http://schema.org/OwnershipInfo)

* [LocationFeatureSpecification - schema.org](http://schema.org/LocationFeatureSpecification)

* [WarrantyPromise - schema.org](http://schema.org/WarrantyPromise)

### Laws

http://docs.statedecoded.com/api.html   
becomes, for example
* /.well-known/identity/:id/collections/schema.org:Law ➜ http://docs.statedecoded.com/api.html#method-law  

* [Street performers. (§ 12.16.170)—Cambridge, MA Decoded - Cambridge, MA Decoded](http://code.cambridgema.gov/12.16.170/)

### Contract Signature 

* [eContracts Version 1.0 Committee Specification 1.0, 27 April 2007](https://www.oasis-open.org/committees/download.php/23987/legalxml-econ-specification-1.0.html#signatory)
