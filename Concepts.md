# Overview
There are several basic concepts to on which the design is based. Understanding these will make using the toolkit easier.

The toolkit architecture centers around two basic components a [[Reader|Readers]] and a [[Writer|Writers]]. The [[reader|Readers]] reads data in one format and the passes that data to a [[writer|Writers]] which writes it to another format. It is that simple.

When a [[reader|Readers]] reads data, it places it in an intermediary data structure which makes accessing the data uniform between components. This data structure is an "[[Abstract Data Type|Concepts#Concepts#abstract-data-types]]" and allows any type of data to be accessed and manipulated in a standardized way.

If all the toolkit did was marshal data from the [[reader|Readers]] to the [[writer|Writers]] it would be useful enough, but the toolkit uses a [[Transform Engine]] to pass the data to other components before the [[writer|Writers]] so other processing can occur. This allows data read in to be then _filtered_, _validated_, _transformed_ and _mapped_ to a different structure before being written. Now we have a toolkit which can solve complex data exchange problems.

# Transform Engine
The core operational component of the toolkit is the [[Transform Engine]] (a.k.a. the engine). It is this component which controls the life cycle and processing flow of data through the various components. The engine is responsible for calling the [[Readers]] to read a record from some source, and pass that record through each of the processing stages (i.e. components) until the reader has no more data. The engine then performs any configured post-processing tasks and exits. 

Transform Engines are passed a configuration in the form of a (JSON) string which it parses to determine what components are to be loaded and passed data for processing. The configuration string instructs the engine what components to load and how to configure each of those components. The toolkit comes with a `Loader` class which reads a text file from disk and is used to allow the easy invocation of a variety of complex data exchange jobs from a collection of "job" files. It is a common practice to develop a library of batch jobs which are run as is or tweaked with a simple text editor before being run. The loader class makes it easier to run complex jobs from `cron`, `at` or another scheduler capable of running simple commands.

# Run Cycle
The engine starts by running a set of pre-processing [[Tasks]] and if there are no critical errors, entering a main loop reading in a record with the [[Readers]], passing it through sets of [[Filters]], [[Validators]], and [[Transformers]] before passing it through a [[Mapper|Mappers]] and one of the configured [[Writers]]. After the record is written, the loop cycles through again until there are no more records to be read. The following is the basic flow of the default [[Transform Engine]]:

[[/images/EngineFlow.png|alt=Coyote DX Transform Engine Flow]]

## Phases
When the [[Transform Engine]] runs, it goes through a set of _**phases**_:
* **Pre-Processing** - a set of [[Tasks]] which are run before the other components are created.
* **Read** - Read in a record from some source using a particular format or protocol.
* **Filter** - Remove data which is not to be processed.
* **Validate** - Run a series of checks on the data which made it past the filters.
* **Transform** - Modify the data in some way.
* **Mapping** - Move the data to a target record format for writing to some target.
* **Write** - Write the mapped data to some target location in a particular format or protocol.
* **Post-Processing** - execute a set of [[Tasks]] after all the data has been read, processed and written.

The Pre and Post processing tasks allow files to be retrieved to the local system for processing and the results sent to another location. They can also be used to manage the files on the local system and to perform clean-up and housekeeping functions.

Not all phases are required. It is possible to just configure the engine to run some tasks and be done. Sometimes developers will write their own set of validation rules then read a set of records, running them through validation rules to generate a report on the data. It is possible to have several batch jobs which just move data around your system, renaming files and creating generational backups.

# Abstract Data Types
In general terms, an Abstract Data Type is a construct for interacting with the internal structure of data. There is no domain logic (e.g. a data model or business rules) bound to the data type. Its sole purpose is to provide a uniform way to interact with the underlying data.

The Coyote DX toolkit uses the [DataFrame](https://github.com/sdcote/dataframe) library to manipulate an array of bytes which represents an array of typed data fields. It allows the developer to work with abstract collections of typed data in a generic manner. It is a [[DataFrame]] which represents a record which is read in by a [[Reader|Readers]] and written by a [[Writer|Writers]]. Each field in a [[DataFrame]] has a name (optional) and type (such as Date, Float, Long, String, etc.) and a value (also optional).

Since [[DataFrames|DataFrame]] are just a generic data access mechanism, they are used for a variety of tasks. The [[DataFrame]] is used, for example, as a generic configuration object. It is used to marshal JSON data into an abstract structure (think lightweight document object model) and provide programmatic access to data represented by the JSON string. [[DataFrame]] is a hierarchical, self-describing, type-aware, binary data type which can be used for a variety of tasks.

# Context
The entire process runs in an operational context called a [[Transform Context]] which allows all the components to share data. When the [[Transform Engine]] is created, it creates a new [[Transform Context]] and begins to place a variety of data in it for the components within the engine to share.

The [[Transform Context]] is shared by all components in the [[Transform Engine]] and is present when components are created, opened, processed and closed. There is only one [[Transform Context]] which lasts the life of the engine.

It is possible to interrupt the [run cycle](#run-cycle) by setting the [[Transform Context]] into an error state. Since the [[Transform Context]] is checked before each phase, it is possible to abort the run if, for example,  pre-processing [[Tasks]] fail. Of course, this is all configurable.

There is a second operational context known as the [[Transaction Context]] which only lasts the life of one read-write cycle and allows components to share data relating to the current record being passed through and processed by the components in the engine.

When a [[Reader|Readers]] reads a record, it places the record in the [[Transaction Context]] for the other components to access. Once the [[Writer|Writers]] writes the record, the [[Transaction Context]] is deleted by the engine and a new one created for the next cycle through the components.

There are two ([[DataFrame]]) records in the [[Transaction Context]]; the first is the _**source frame**_ read in by the [[Readers]], the second is the _**working frame**_ which all the components take turns accessing and processing. The source frame should not be modified, its purpose is to represent the original data read in by the [[Readers]]. This is important since the working frame is expected to change as it is passed through [[Filters]],  [[Transforms]] and [[Mappers]].

## Listeners
[[Listeners]] are notified and passed a reference to the context at various points in [run cycle](#run-cycle) allowing them to perform processing outside of the context. This allows external transformations to be started ([[Readers]] triggered by [[Listeners]]) based on the state of the data in a context. This allows the self-orchestration of complex data transforms if desired. Through the use of [[Listeners]], it is possible to create very sophisticated integration solutions beyond the read-transform-write use case.

It is through the [[Listeners]] that external systems can be integrated with the mediation process by providing visibility to the data and its various states as it flows through the transform.

## Transforms
Like [[Listeners]], [[Transforms]] are passed a reference to the context and have the ability to modify that data any way it sees fit. As a rule, [[Transforms]] only change data, but may be designed to act in a manner similar to a [[Listener|Listeners]] and trigger external processing. Some [[Transforms]] have been written to trigger processing in external systems and to record the results of that processing in the _**working frame**_ or the [[Transaction Context]] such as performing a database lookup or web service call to enrich the _**working frame**_. [[Transforms]] , unlike [[Listeners]] are expected to modify data if necessary.