# BNF, grammar and validation

At the October 2016 interop in Trieste the DAL group decided to delay putting the ADQL 2.1 working draft forward for the next stage of review because there were questions about the validity of the BNF definition of the language grammar included in the specification.

In the past, the BNF definition of the language grammar has been treated as a human readable resource that was interpreted manually by people developing ADQL parser implementations.
 
The October 2016 decision added a new requirement that the BNF definition of the language grammar needed to be machine readable and had to be validated against a set of standard queries.

At the time of the decision we didn't know the extent of the issues with the existing BNF definition. We knew that it had not been validated, and that based on our own experience of working with it, we did not expect it to be machine readable, or consistent.

## The state of the current BNF

The following analysis is based on the BNF grammar definition from the ADQL-2.1 working draft dated [2nd May 2016](http://www.ivoa.net/documents/ADQL/20160502/index.html). 

This is the version of the BNF grammar definition that was imported into the *Lyonetia* project on the [15th June 2016](https://github.com/ivoa/lyonetia/commit/0a30d7fa4ee306bf49c0aefbbf50b845918fbe16).

The current 'BNF' is not written in the BNF. 








