# Registry of known CSIRT/CERT types

  * version: 1.1
  * Authors: L. Aaron Kaplan <kaplan@first.org>, Thomas Schreck, Alexander Jäger


## Overview

This document describes the registry of known CSIRT/CERT types. It aims at listing all known types of CSIRT/CERTs based on their constituency.

## Definitions
We will use the word CSIRT and CERT interchangeably. Both denote any type of IT security and incidence response team.
A team can be located in different host organisations and have varying mandates ("constituency" in this document).

## Change process of this document

See [CONTRIBUTING.md](https://github.com/FIRSTdotorg/global-irt/blob/master/CONTRIBUTING.md)

This document is hosted on github. Github allows us to create [pull requests](https://help.github.com/articles/using-pull-requests/). Different pull requests get merged together to create a new version of this document. The maintainers of this document will accept pull requests (with some possible discussion) via github and create a new version.
Github will be used to tag older versions. 

Since this page is a wiki, anyone with group permissions may edit it as well.
Please do *not forget* to increase the version number after an update to the list of CSIRT types.

## Motivation

In processes automating incident handling, a contact lookup for a specific CSIRT might be required. Based on the **type of the CSIRT**, an incident might be sensibly reported to a specific CSIRT or not. However, as of the time of this writing, there was no registry of known enumerations of CSIRT types.


## List of known types

The most current version and also machine readable list can be found in [latest.json](https://github.com/FIRSTdotorg/global-irt/blob/master/cert-types/latest.json).  Please only update the list of known types there.

#NREN
National Research and education network. Also often called "academic CERT".


#PSIRT
Product CERT being in charge to handle vulnerabilities and or potential incidents related to products in their responsibility.

#national
A national Incident Response team is in charge to handle incidents affecting the vast majority of the citizens.

#sector
A sector CERT. Often for critical infrastructures. Examples include Energy CERTs, 

#Government
Government CERT. 

#Enterprise
Enterprise Incident Response teams handle incidents affecting or occuring in their organisation.
E.g. Cisco Systems CSIRT

#as a service

#PIRT
Privacy incident response team handles potential Incidents affecting data privacy of users / customers.
E.g. Adobe Product Security Incident Response Team, Siemens Product CERT. 
