# Overview 
The Coyote DX project is a toolkit for developers to read and write data from and to different sources and formats. It is designed to provide a quick (5 minutes or less) route to basic extraction, transformation and loading (ETL) of data.

The goal has evolved into creating a data exchange tool along the line of a build tool similar to Maven, Gradle and Ant, where a configuration file (`pom.xml`, `build.gradle` and `build.xml` respectively) is written and run (`mvn`, `gradle` and `ant` respectively). The result being data read from one system and written to another.

### Problem Domain

Coyote DX is intended to bring together basic tools for reading, writing and marshaling data between systems. Primarily, reading data from one system and writing it into another.

This toolkit was created during the prototyping of interfaces between multiple back office systems and SaaS instances where CSV files and database records were needed to be exchanged with web services. The SaaS instances could only support web service interactions, but the back office systems only supported flat file (CSV,JSON) or database (JDBC) access. This toolkit allowed the development team to read data records in one format and write them to another allowing for bi-directional data flow using a simple command line interface.

Once we fully understood the exchange and modeled the database, CSV files and web service endpoints, we turned everything over to the application development teams who developed the production integration components with the corporate standard ETL products.

### A Toolkit, Not a Framework

This is not an ETL framework. It is a collection of Java code which reads and writes data in different formats in a shared operational context using a standardized life cycle. Unlike frameworks which require the developer to write code in a particular way, the operator simply edits a configuration file (in [[JSON|http://json.org/]]) and call the job processor to use that configuration.

The primary goal of this project is to create a feature-rich JAR which can be used from the command line like this:
```
java -jar CoyoteDX.jar extract_my_data.json
```
where we can just edit the `extract_my_data.json` file and re-run the job again with the changes.

No "coding" is necessary, the internal transform engine can be used as it is to read from a source and write to a target all controlled by the simple configuration file. The configuration file controls what tools are called from the library at particular points in the transformation engine run cycle.

There are may useful tools in the Coyote DX library already with more being written weekly. These tools read data, perform tasks and write data and can be used for a variety of applications.

### Use It In Your Code

This toolkit has many classes which can be called in different contexts. If you want a component to read CSV files or write fixed length records, just include Coyote DX in your class path and use the classes in your code. The toolkit is small so it can be included with little burden on your project.

Unlike a traditional framework, the Coyote DX toolkit does not "dictate the architecture" of your application. It provides atomic functionality which can be called from within an application. 

### Lightweight

This toolkit does not require a server or any other enabling technologies which makes it ideal for prototyping, testing, troubleshooting and development activities. It is single threaded, meaning it is easy to troubleshoot and debug. It is lightweight in that it only needs a few small libraries (included in the FatJar). It has been run from laptops during design meetings to test basic assumptions and profile data from the command line as well as team servers (via **at** and **cron** ) to perform data migration tasks and implement full integrations with back office and external systems.

Most of the codebase comes from projects in the utility industry which uses embedded systems running in the field for the collection of grid telemetry. Notoriously limited in resources, field devices can not support large generic libraries with their equally large footprints and assumptions of copious memory, processing, storage and network bandwidth. This code is designed from the bottom, up with an eye to efficiency and eliminating bloat. So go ahead, run it on your Raspberry Pi; you will have plenty of room for your own code and data.

### Cloud Ready
The codebase is designed to run in small containers where there may not be a file system or runtime containers. Much of the code on which Coyote DX is based runs in Docker or Heroku without modification. The idea is that the needs of cloud components are different from traditional applications and the codebase must support this style of scalability. 

### IoT - The Internet of Things
The toolkit natively supports IoT concepts and principles. As mentioned above, Coyote DX was born in field telemetry for the utility industry and used to enable distributed computing years before the term IoT was coined. Coyote DX was created from the codebase developed to implement parallelized distributed computing in resource limited environments. This means that this toolkit is vectored toward operating on multiple instances each running in parallel within small runtime environments. These tools are designed to facilitate the exchange of data in the most efficient and manageable manner possible.

# Extensibility

It is possible, and encouraged, to write your own [[Readers]], [[Writers]], [[Tasks]], [[Transforms]], [[Validators]] and [[Listeners]] to meet your needs and have the toolkit (actually the [[Transform Engine]]) call them as you specify in your job configuration. As long as they are in your class path and implement the appropriate interfaces, the engine will use them as you specify in the configuration. For example, your transformation logic may be far to complex for simple, generic tools to handle. In this case it is possible to encapsulate all your business logic in a [[transform|Transforms]] and place it in the transform section of your configuration. All the other tools can still be used and your custom logic is all that needs to be developed and maintained.

There are other projects which extend this toolkit, contributing tools and components of their own. The **[CoyoteFT](https://github.com/sdcote/coyoteft#overview)** project offers support for SFTP, FTP, FTPS and SCP allowing you to send and receive files as part of your pre and post processing [[Tasks]]. Using CoyoteFT it is a simple matter to download a file from one system, transform it and upload it to another in a different format.

The **[CoyoteWS](https://github.com/sdcote/coyotews#overview)** project contributes  [[Readers]], [[Writers]] and other components to interact with other systems via SOAP and ReST web services. True to the toolkit goals, the components can be utilized without writing code and included in existing Coyote DX configuration, but it also contributes useful classes which can be called from your own Java code to make using web services easier.

Another Coyote DX project is **[CoyoteSN](https://github.com/sdcote/coyotesn#overview)** which uses the [SNapi](https://github.com/sdcote/snapi#servicenow-api-snapi) Java library to support [[Readers]] and [[Writers]] for ServiceNow data. With [CoyoteSN](https://github.com/sdcote/coyotesn#overview) it is possible to easily and quickly exchange data between a ServiceNow instance and almost any back office system; with little or no coding.

Like [CoyoteSN](https://github.com/sdcote/coyotesn#overview), it is expected that other product specific projects will be written to make integrating with systems and technologies as easy as adding a [[reader|Readers]] or [[writer|Writers]] to a Coyote DX configuration file.

There is even a user interface in the works, CoyoteUI, which allows you to create a web interface into a running Coyote DX instance to manage long-running jobs or services. Keeping true to its modularity, you can optionally contribute "Web Nuggets" to the installation and host your own HTTP pages and processing (or your own web services if desired). Again, CoyoteUI is not required and can be added to an existing installation only if that instance needs this capability. The primary use case is a single instance containing CoyoteUI and that instance would send and receive commands from other Coyote DX instances running in that subnet.

Bottom line: deploy only the components you need for your task at hand but if you need more, it is easy to add other components to those instances as necessary.
