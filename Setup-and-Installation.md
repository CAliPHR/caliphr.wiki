The following sections detail how to setup and install a local instance of the CAliPHR application for testing purposes.  It assumes the two applications (web and service) and database are on the same Windows host (though it could be configured to run on multiple servers and platforms as well).

# Database Setup
* Install [PostgreSQL 9.4.x](https://www.postgresql.org/download/) or later with the `pgcrypto` extension
* Connect to the database using a SQL client ([pgAdmin](https://pgadmin.org) is recommended).
* Open a SQL window and execute the contents of [caliphr/database/schema/caliphr.sql](../blob/master/database/schema/caliphr.sql) and [caliphr/database/reference/reference_data.sql](../blob/master/database/reference/reference_data.sql).
* Create a Login Role called `caliphr_db_user` with password `'n6N6pJgqjp2re9G'`.  For simplicity, give this user role privileges of superuser.  (For production applications, you would want to restrict the user's access).
* Create a database with default settings with the name `caliphr_db`.

# Eclipse Setup (tested with Eclipse Neon)
* Before launching your eclipse, you need to apply the Lombok plugin.  Follow the instructions [here](https://projectlombok.org/download.html).  (Basically, download and run `lombok.jar` by double clicking on it, and select the location of your Eclipse installation).
* Make sure your Eclipse is set up to use a JDK, not only a JRE.  (JDK 8.0 or higher is required).  It is also suggested to configure your Eclipse to use at least 1024mb of memory (such as by setting `-Xmx1024m` in the `eclipse.ini` file)
* Clone the [caliphr repo](../../) in your workspace (or download and extract the zip file).
* Select `File -> Import -> Gradle Project` and select the `caliphr `folder as your root directory.  Select Finish.
* Once finished importing, there will be many build errors showing in the Problems view.  This is because there are still several files that need to be generated in the next steps.
* In the Gradle Tasks view, run the `classes` task (in the `build` group) of the `caliphr-hqmf` project.
* In the Gradle Tasks view, run the `classes` task (in the `build` group) of the `caliphr-web` project.
* In Package Explorer, right-click on the `caliphr-hqmf` project and select `Gradle -> Refresh Gradle Project`
* In a short while your project should be built error-free in eclipse.  In some instances you may need to also select `Project -> Clean` and/or restart your eclipse for all build errors to resolve.  (You may see errors in various `.xsd` files that can be safely ignored.)

# Bundle Download
* The measure bundle must be downloaded separately from the [Project Cypress](http://projectcypress.org/) site at [https://cypressdemo.healthit.gov/measure_bundles/bundle-2.6.0.zip](https://cypressdemo.healthit.gov/measure_bundles/bundle-2.6.0.zip).  (If you do not have an account already, sign up for one [here](https://cypressdemo.healthit.gov/users/sign_up).)
* Unzip the file contents to `C:\nlm-bundle\2.6.0`.  (This is the default location but is configurable by setting the `BUNDLE.FILESYSTEM.ROOT` property in the `service.yaml` file in the `caliphr-service` project)
* To load the value sets and codes into the database, a process needs to be run triggered by a `JUnit `test.  (It is not really a unit test, but is just a means of launching the process).  In eclipse, type `Ctrl-Shift-R` and open the file `TestValueSetBundleImportProcess.java`.  Right-click on the `processBundleValueSets()` method and select `Run as -> JUnit Test`.

# Configuration
* By default, the configuration points to SMTP on localhost port 25.  If you do not have an SMTP server, it is recommended to install one intended for testing such as [Papercut](https://papercut.codeplex.com/).
* By default, an application user `test@test.com` is created.  If you wish, you can change this in the database by editing the row in the `caliphr.application_user` table.

# Launching the Application
* Launch the back-end services application by running the `tomcatRunWar` task (in the `gretty` group) of the `caliphr-hqmf` project.  (`jettyRunWar` and some other tasks also work for this purpose)
* Once fully initialized, launch the web application by running the `tomcatRunWar` task (in the `gretty` group) on the `caliphr-web` project.  (`jettyRunWar` and some other tasks also work for this purpose)
* Access the application at [https://localhost:8445/](https://localhost:8445/)
* Login with user `test@test.com` with initial password `'123456'`.
* An email will be generated with a link to change your password after initial login.  (Find the email in PaperCut).

# XDS.b Gateway
* If you choose to send CDA files to the XSD.b Gateway (like from a messaging/integration solution such as [Mirth Connect](https://www.mirth.com/)), configure your sending program to the following URL for the web service: `http://localhost:8081/ws/XDSb.wsdl` (or `https://localhost:8444/ws/XDSb.wsdl`).