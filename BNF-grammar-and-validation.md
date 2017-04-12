At the [October 2016 interop in Trieste](http://www.adass2016.inaf.it/index.php/13-ivoa-interop) the DAL group decided to [delay putting the ADQL 2.1 working draft forward for the next stage of review](http://wiki.ivoa.net/internal/IVOA/InteropOct2016DAL/adql-20161022-002.pdf#5) because there were questions about the validity of the [Backus–Naur form](https://en.wikipedia.org/wiki/Backus%E2%80%93Naur_form) (BNF) definition of the language grammar included in the specification.

Prior to this, the BNF definition of the language grammar has been treated as a human readable resource that was interpreted manually by people developing ADQL parser implementations.
 
The October 2016 decision added a new requirement that the BNF definition of the language grammar needed to be machine readable and had to be validated against a set of standard queries.

At the time of the decision we didn't know the extent of the issues with the existing BNF definition. We knew that it had not been validated, and that based on our own experience of working with it, we did not expect it to be machine readable, or consistent.

## The current BNF

The following analysis is based on the BNF grammar definition from the ADQL-2.1 working draft dated [2nd May 2016](http://www.ivoa.net/documents/ADQL/20160502/index.html). 

This is the version of the BNF grammar definition that was imported into the *Lyonetia* project on the [15th June 2016](https://github.com/ivoa/lyonetia/commit/0a30d7fa4ee306bf49c0aefbbf50b845918fbe16).

For clarity we will use the term *current grammar* to refer to this version of the BNF language definition.

For clarity we will use the term *new grammar* to refer to the new, machine readable and verifiable, version of the ADQL grammar that we are attempting to develop.

For simplicity, the following discussion is based on the simple definitions and examples given in the Wikipedia entries for [BNF](https://en.wikipedia.org/wiki/Backus%E2%80%93Naur_form), [ABNF](https://en.wikipedia.org/wiki/Augmented_Backus–Naur_form) and [EBNF](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form).

We know that more technical and definitive definitions must exist for all of these, but for now the Wikipedia entries are enough for our purposes.

If you know of alternative descriptions for any of these terms please add them to this document as additional section or just as links or footnotes. 

## Standard BNF

It is clear that the *current grammar* does not use a standard form of BNF. The following list is not intended to be exhaustive, but it does highlight some of the key issues.

* Standard BNF does not support multi-line rules. 
* String literals should be enclosed in quotes
* Non-standard syntax for denoting optional elements.
* Non-standard syntax for denoting repeated elements.
* Missing declaration of where white space is required.
* Missing declaration of where optional white space is allowed.

## Alternative forms 

Before we try to re-write the *current grammar* to match a strict definition of BNF, it is worth looking at some of the BNF variants or extensions that have been developed to make it simpler to use, or to adapt it to a specific application.

### Augmented BNF

[Augmented BNF](https://en.wikipedia.org/wiki/Augmented_Backus–Naur_form), define by [RFC 5234](https://tools.ietf.org/html/rfc5234) is used for defining [IETF](http://ietf.org/) communication protocols. Augmented BNF itself is probably not a good fit for our purpose, however it is included here as a comparison to show how the rules of BNF can be interpreted in a different form.

### Extended BNF

[Extended BNF](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form) is better suited to defining a formal language, such as a programming language or in our case a query language.

There are many different variants of EBNF. However, the [International Organization for Standardization](https://www.iso.org/) has defined an ISO standard form [ISO/IEC 14977:1996](https://www.iso.org/standard/26153.html) used in part for defining other ISO standards.

The full text of the standard for ISO 14977 can be [downloaded](http://standards.iso.org/ittf/PubliclyAvailableStandards/s026153_ISO_IEC_14977_1996(E).zip) as part of the standards that are publicly available under [JTC1](http://standards.iso.org/ittf/PubliclyAvailableStandards/index.htm)

### Advantages over BNF

The following features of EBNF may be relevant to our purpose:
* multi-line rules, using `;` as the terminating character.
* multi-line comments, using `(*` and `*)`.
* optional elements, using `[...]`.
* repeated elements, using `{...}`.

However, it is worth noting that in general it is possible to translate from one form of EBNF into another, and that all forms of EBNF can be translated into BNF.

In which case may be better for us to define our own form of EBNF, that matches our own application, rather than adopting the ISO 14977 definition completely.

# Next steps

Based on what we have found so far, we can see two main approaches we could take to creating the machine readable *new grammar* for ADQL.

The first approach would be to start with the *current grammar* and attempt to modify it produce a machine readable form that can be validated as an EBNF grammar.

The problem with this method is that it is uncertain whether the *current grammar* is even consistent within itself.

The *current grammar* was developed over a period of time with different people contributing different sections, with no formal method in place for verifying that a rule change did not cause unintended side effects.

The danger of using the *current grammar* as the starting basis for the developing the *new grammar* is that we get tied up in loops trying to untangle unintended contradictions inherent in the *current grammar*.

An alternative approach be to start with a blank slate, and develop the *new grammar* for ADQL from the ground up.

Although this sounds like a lot of work, we can still make use the *current grammar* as a basis for adding rules by taking one rule at a time from the *current grammar* and adding it to the *new grammar*, along with a set of test queries that validates the rule.

The advantage of this approach is that we can ensure that the *new grammar* is ***always*** machine readable and verifiable right from the start.

## Collaborative development

Starting with a clean slate and adding the rules one at a time also lends itself better to collaborative development.

We can make use of the GitHub [pull request](https://help.github.com/articles/about-pull-requests/) mechanism for merging each new rule into the main specification as it is developed.

If we start with a reference copy of the *current grammar* and comment out each rule, or part of rule, as it is transferred to the *new grammar*, this will enable us to keep track of how much has been done and what remains to be validated.

In contrast, attempting to manage a collaboration where everyone has a go at hacking the *current grammar* at the same time feels like a recipe for chaos.

# Initial experiments

## bnfparser<sup>2</sup>

This [sub-project](../tree/master/src/docker/bnfparser) uses the [bnfparser<sup>2</sup>](http://bnfparser2.sourceforge.net/) BNF parser to test a simple EBNF definition of a query language.

We intend to develop this example further to include a majority of the rules from the *current grammar*.

## Other projects ..

We invite others to suggest alternatives tools and method that we can use to develop the *new grammar*.

We can then present these to the working group, either on the mailing list or at the May [interop meeting in Shanghai](http://ivoa2017shanghai.csp.escience.cn/dct/page/1).

Where possible, contributing working examples deployed in Docker containers that can be run quickly and easily will help us to evaluate the tools without having to struggle with multiple different methods for installing and running them.

# Sources
* [The language of languages](http://matt.might.net/articles/grammars-bnf-ebnf/)
* [Notations for context-free grammars](http://www.cs.man.ac.uk/~pjj/bnf/bnf.html)
* [A summary of the ISO EBNF notation](http://www.cl.cam.ac.uk/~mgk25/iso-ebnf.html)
* [Augmented BNF](https://en.wikipedia.org/wiki/Augmented_Backus–Naur_form)
* [Extended BNF](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form)
* [EBNF: A Notation to Describe Syntax](https://www.ics.uci.edu/~pattis/ICS-33/lectures/ebnf.pdf)
