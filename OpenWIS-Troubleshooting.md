#OpenWIS Troubleshooting

## Purpose and structure
This page is for the benefit of developers / integrators or support users. 

## Page Structure 
Currently there are 3 lightwwight repositories which contribute to the OpenWIS software as well as the automatic deployment and testing 

* OpenWIS Code (See https://github.com/OpenWIS/openwis)
   * See the [[Openwis Wiki | https://github.com/OpenWIS/openwis/wiki]] and issues sections


* OpenWIS Integration Issues (See https://github.com/OpenWIS/openwis-deploy)
   * See the [[Openwis Deploy Wiki | https://github.com/OpenWIS/openwis-deploy/wiki]] and issues sections

* OpenWIS Test Issues (See https://github.com/OpenWIS/openwis-automated-tests)
   * See the [[Openwis Test Wiki | https://github.com/OpenWIS/openwis-automated-tests/wiki]] and issues sections

##Viewing information / issues

Each repository can be accessed via the [[main OpenWIS page | https://github.com/OpenWIS/ ]] as well as other projects within the OpenWIS association.

## General Integration Issues

Some Issues for convenience which occasionally need attention are also documented here below for supporting integration:

* Cloudbees IP Change - See https://github.com/OpenWIS/openwis-deploy/issues/6

For other issues with Cloudbees, their support available from their site should be used to create a new request https://cloudbees.zendesk.com/hc/en-us

## Common Exceptions and Solution

###Synchronization errors

####Issue
There is a known issue that if multiple schedules run at the same time an issue can occur whereby several of the jobs con't succeed (write dependencies check issues are reported in the logs). This is due to the way the transaction is implemented and is a known issue from 3.13 onwards.

####Solution / Guidance
Schedules should be set up to run not the same time (Setting up schedules to run at least 1 minute apart solves the issue)