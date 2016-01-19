This page reflects the current status of the OpenWIS uplift and regressing test development.

If changing this, please enter a log message explaining the change in the **Edit Message** entry box below.

## Uplift

Definitions:

- **Not Started**: The work on the uplift has not yet started but may have been scheduled or assigned.
- **In Progress**: Work on the uplift has started
- **Working Locally**: The subsystem has been uplifted on the local development environment of the assignee, but has not yet been integrated into the test AWS stack.
- **Integrated**: The subsystem has been uplifted and integrated into the test AWS stack, but the regression tests have not been complete or are currently failing.
- **Fully Integrated**: Subsystem has been uplift, integrated into the test AWS stack, and tests are passing.  Remaining work like writing up the deployment procedures is not yet complete.
- **Complete**: The sub-system has been uplifted and is running on the AWS stack.  Enough documentation is available in order for other participants to uplift this subsystem in their own environments.

Subsystem | Assigned To | Current Status | Remarks
-------|-------------|-----------------|------
Staging Post | UKMO | Fully Integrated |
Security Services | MF | Fully Integrated | OpenAM is patched and not automated and therefore the Security Service Stack is manually configured and saved as an image
Database | UKMO | Fully Integrated |
Solr | UKMO | Fully Integrated |
Data Services | BoM | Fully Integrated |
User Portal | KMA | Fully Integrated | Only Integrated with Security Service with downgraded java version
Admin Portal | KMA | Fully Integrated | Only Integrated with Security Service with downgraded java version

## Automated Tests

- **Not Started**: Writing of the tests have not yet started.
- **Passing Locally**: The tests have been written and are passing on the local environment.
- **Integrated**: The tests have been automated and have been integrated into the AWS test stack.
- **Complete**: The tests have been automated and integrated into AWS test stack, and are running as part of the nightly build.

Module | Assigned To | Current Status | Remarks
-------|-------------|----------------|---------
Staging Post | UKMO | Complete | Manual tests have been written and are passing locally and on Integration.
Security Services | MF | Complete | JMeter tests written and passing locally and on Integration.
Database | UKMO | Complete | 
Solr | UKMO | Complete | 
Data Services | BoM | Complete | 
User Portal | BoM | Complete | 
Admin Portal | BoM | Complete | 