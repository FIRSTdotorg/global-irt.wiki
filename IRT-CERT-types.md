# Registry of known IRT types

  * version: 1.1
  * Authors: L. Aaron Kaplan <kaplan@first.org>, Thomas Schreck, Alexander Jäger


## Overview

This document describes the registry of known IRT types. It aims at listing all known types of IRT based on their constituency.

## Definitions
A team can be located in different host organisations and have varying mandates ("constituency" in this document).

## Change process of this document

See [CONTRIBUTING.md](https://github.com/FIRSTdotorg/global-irt/blob/master/CONTRIBUTING.md)

This document is hosted on github. Github allows us to create [pull requests](https://help.github.com/articles/using-pull-requests/). Different pull requests get merged together to create a new version of this document. The maintainers of this document will accept pull requests (with some possible discussion) via github and create a new version.
Github will be used to tag older versions. 

Since this page is a wiki, anyone with group permissions may edit it as well.
Please do *not forget* to increase the version number after an update to the list of IRT types.

## Motivation

In processes automating incident handling, a contact lookup for a specific IRT might be required. Based on the **type of the IRT**, an incident might be sensibly reported to a specific IRT or not. However, as of the time of this writing, there was no registry of known enumerations of IRT types.


# Typology

The most current version and also machine readable list can be found in [latest.json](https://github.com/FIRSTdotorg/global-irt/blob/master/cert-types/latest.json).  Please only update the list of known types there.

##CSIRT
Computer Security Incident Response Team is responsible for operational environments.

###National
A national Security Incident Response team is in charge to handle incidents affecting the vast majority of the citizens.

###Governance
Government SIRT is responsible for the government network.

###NREN
National Research and education network. Also often called "academic CSIRTs".

###Sector
A sector CSIRT. Often for critical infrastructures. Examples include Energy CSIRTs. 

###Organizational
Enterprise Security Incident Response Teams handle incidents affecting or occuring in their organisation.

###Consulting
Company which is providing the service to others.

##PSIRT
Product Security Incident Response Team being in charge to handle vulnerabilities and or potential incidents related to products in their responsibility.

###Organizational
Enterprise Incident Response teams handle incidents affecting or occuring in their organisation.

###Consulting
Company which is providing the service to others.

##PIRT
Privacy Incident Response Team handles potential Incidents affecting data privacy of users / customers.

###National
A national Privacy Incident Response Team is in charge to handle incidents affecting the vast majority of the citizens.

###Governance
Government PIRT is responsible for goverment networks.

###NREN
National Research and education network. 

###Sector
A sector PIRT. Often for critical infrastructures. 

###Organizational
Enterprise Privacy Incident Response teams handle incidents affecting or occuring in their organisation.

###Consulting
Company which is providing the service to others.