# Getting Started

This page will describe how to get started with OpenWIS, from setting up your development environment, to checking out your code, through to testing OpenWIS on your machine.

## Development Setup on Windows

### Dependencies

You will need the following:

- [Java SE JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html): 
    The latest of Oracle JDK is recommended due to the lack of an official Windows release of OpenJDK 1.7
    or publicly available releases of Oracle JDK prior to the current release.
- [Eclipse](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/mars2): Latest version for Java EE Developers
- [Apache Maven 2.2.1](https://archive.apache.org/dist/maven/maven-2/2.2.1/binaries/apache-maven-2.2.1-bin.zip)
- [GitHub Desktop](https://desktop.github.com/)
- [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- [Vagrant](https://www.vagrantup.com/downloads.html)

Install the above dependencies.  Usually the defaults should suffice.

#### Installing The JDK

#### Installing Apache Maven

#### Installing GitHub Desktop

1. Install GitHub Desktop

2. Login using your GitHub user account.

3. In the "Configure Git" screen, enter your name and email address.

    ![gh-config-2](images/proc/GitHub-config-2.png)

4. In the "Repositories", press "Skip".

    ![gh-config-3](images/proc/GitHub-config-3.png)

#### Installing VirtualBox

#### Installing Vagrant

### Cloning The Repository

1. Open a browser and go to the [OpenWIS Github Project](https://github.com/OpenWIS/openwis).  You will need an account to access the OpenWIS code base.

2. Create a fork from OpenWIS by pressing the "Fork" button.  You should have a complete copy of the OpenWIS repository.

    ![gh-fork](images/proc/gh-fork.png)

3. Open a command line and create a directory to contain the OpenWIS project code:

        C:\> cd c:\
        C:\> mkdir Projects

4. Open GitHub Desktop and click the plus button at the top-left ("Create, clone or add a local repository").

5. Click "Clone" and select your user-name in the list on the left.  Search for "openwis" on the right.  Click "Clone repository".

    ![gh-clone](images/proc/GitHub-clone.png)

6. Locate the project directory to clone the repository into (e.g. "C:\Projects").

    ![gh-clone-dest](images/proc/gh-clone-dest.png)

    Wait for the repository to be cloned.

    ![gh-cloning](images/proc/gh-cloning.png)

7. Once the repository has been clone, switch to the `develop` branch.

    ![gh-change-branch](images/proc/gh-change-branch.png)

### Initial Build

1. Perform an initial build of OpenWIS to confirm that the project was cloned correctly:

        C:\Projects\openwis> mvn clean exec:exec
        C:\Projects\openwis> mvn clean install -P openwis -Dfile.encoding=UTF-8
        C:\Projects\openwis> mvn clean install -P user -Dfile.encoding=UTF-8
        C:\Projects\openwis> mvn clean install -P admin -Dfile.encoding=UTF-8

  Each of the maven projects should complete without error.


### Setting Up Eclipse

1. Open up Eclipse

2. Open up the Eclipse preferences and make the following changes:

    1. In "Java -> Compiler", set the JDK Compliance level to `1.7`.

3. Open the "Project" menu and turn off "Build Automatically".

4. Some additional plugins will need to be installed to cover Maven lifecycle goals.  Without then, the Eclipse project
   will have a number of build errors.   They are:

    - [cfx-codegen-plugin](https://github.com/ryansmith4/m2e-cxf-codegen-connector): Plugin to handle the Maven lifecycle
        plugin which generates Java code from SOAP WSDLs

    To install the plugins:

    1. Click the "Help" menu and select "Install New Software"

    2. In the "Work with" entry box, copy the following URL:

        <https://github.com/ryansmith4/m2e-cxf-codegen-connector.update/raw/master/org.eclipselabs.m2e.cxf.codegen.connector.update-site>

    3. Click "Next".

    4. Select all checkboxes in the tree and click "Next".

    5. Accept the licence and click "Finish".

    6. When asked about unsigned code, click "Yes".

    7. Finally, when asked to restart Eclipse, click "Yes".

### Importing The Project

1. Click "File -> Import" and select "Existing Maven Projects".  Click "Next".

2. Select the root directory of OpenWIS (e.g. "C:\Projects\openwis").  The list of projects will appear.

3. Click "Deselect all" and select the following projects:
    - openwis-management-client
    - openwis-management-service-common
    - openwis-management-service-ejb
    - openwis-management-service-ear
    - openwis-dataservice-common-utils
    - openwis-dataservice-common-domain
    - openwis-dataservice-common-timer
    - openwis-dataservice-cache-core
    - openwis-dataservice-cache-ejb
    - openwis-dataservice-cache-webapp
    - openwis-dataservice-server-ejb
    - openwis-dataservice-server-webapp
    - openwis-dataservice-server-ear
    - openwis-portal-client
    - cachingxslt
    - jeeves
    - oaipmh
    - sde
    - openwis-portal-solr
    - openwis-securityservice-war
    - PopulateLDAP
    - openwis-stagingpost
    - openwis-portal (openwis-metadataportal/openwis-portal)

4. Click "Next".

5. Select each imported project, except "openwis-portal", and right click.  Click the "Maven -> Select Maven Profile" menu item.

6. In the dialog box, select the "openwis" profile and click "OK".

7. Select the "openwis-portal" project and right click.  Click the "Maven -> Select Maven Profile" menu item.

8. In the dialog box, select the "user" profile and click "OK".

**NOTE**: You may still have some Eclipse errors due to the use of Maven 2.  Generally Eclipse is used mainly to edit code files.
The application is built from the command line.

### Building

1. To build the application, enter the following commands:

        C:\Projects\openwis> mvn clean install -P openwis -Dfile.encoding=UTF-8
        C:\Projects\openwis> mvn clean install -P user -Dfile.encoding=UTF-8
        C:\Projects\openwis> mvn clean install -P admin -Dfile.encoding=UTF-8

### Testing Using Vagrant

To create a Vagrant test stack for testing OpenWIS locally, run the following command:

    C:\Projects\openwis> vagrant up

This may take a little while.  Once this is done, you will have an OpenWIS instance running locally.

- To log into the user portal:

    1. To authenticate as "admin", follow this link: <http://localhost:8060/openwis-user-portal/srv/xml.user.login?username=admin&password=admin>

    2. Bring up the home-page by going to <http://localhost:8060/openwis-user-portal/>

- To log into the admin portal:

    1. To authenticate as "admin", follow this link: <http://localhost:8060/openwis-admin-portal/srv/xml.user.login?username=admin&password=admin>

    2. Bring up the home-page by going to <http://localhost:8060/openwis-admin-portal/>

- To log into the backend:

    1. Enter `vagrant ssh <machine>` where machine is either:

        - `db`: Database and Solr
        - `data`: Data and management services, and staging post.
        - `portals`: User portals.

- To setup remote debugging 

    - TODO