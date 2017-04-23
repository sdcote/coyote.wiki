# Transforms
One of the tasks with which many must deal is the exchange and transformation of data from one location or system to another. This is a toolkit which provides Java classes to implement basic batch processing. The heart of this toolkit is the Transform Engine.

The Transform Engine encapsulates several components which allows the developer to implement basic Extraction, Transformation and Loading capabilities, all of which are configurable and do not require any coding at all. The use of a Transform Engine Factory allows the developer to pass a file or String of JSON data to the factory and generate a ready to run transform engine.


## Structure
The basic architecture of the utility involves a Transformation Engine which contains the following components:
* **Pre-Process Tasks** - A list of tasks which will be performed in sequence to prepare the environment for the ETL processing.
* **Reader** - responsible for reading data from the data source (e.g. SaaS Instance) and creating and abstract data type (ADT).

* **Validators** - A list of checks the data is passed through to help report issues with data quality.
* **Mapper** - copies data from one field of the source ADT instance to a field in the target ADT
* **Writer** - writes the target ADT to the destination (e.g. database).
* **Post-Process Tasks** - A list of tasks which will be performed in sequence to perform housekeeping after the job runs.

The transform engine is configured and run (in a single thread) to extract data from one source (system) and load it into a target. It is designed to to be called in a variety of applications, but the most common use case is from the command line or as part of a regularly scheduled export job.

## Example
The following is the basic structure of the code to use the Transform Engine in your Java code:

```java
// Get the reference to the file which contains our transformation engine 
// configuration
File cfgFile = new File( "transform.json" );

if ( cfgFile.exists() && cfgFile.canRead() ) {

  // have the Engine Factory create a transformation engine based on the
  // configuration in the file
  TransformEngine transform = TransformEngineFactory.getInstance( cfgFile );

  // run the transformation 
  transform.run();

} else {
  System.err.println( "Cannot read " + cfgFile.getAbsolutePath() );
}
```
It is not necessary to write code to use the Transform engine as the distribution contains a loader and can be called from the command line:
```
java -jar CoyoteDX-X.X-all.jar transform.json
```
The configuration file is very simple, but can be quite complex if need be:
```json
{
  "Reader":{
    "class" : "FlatFileReader",
    "source" : "file://incoming/porqstline.dat",
    "fields" : {
      "Record Type" : { "start" : 0, "length" : 2, "type" : "String" },
      "PO ID" : { "start" : 2, "length" : 10, "type" : "String" },
      "PO Line Number" : { "start" : 12, "length" : 5, "type" : "Integer" },
      "Quantity" : { "start" : 17, "length" : 16, "type" : "Integer" },
      "Item Id" : { "start" : 33, "length" : 18, "type" : "String" },
      "Manufacturer Item Id" : { "start" : 51, "length" : 20, "type" : "String" },
      "Description" : { "start" : 71, "length" : 60, "type" : "String" },
      "Filler" : { "start" : 131, "length" : 4, "type" : "String" },
      "Price" : { "start" : 135, "length" : 16, "type" : "Float" },
      "Ship To Description" : { "start" : 151, "length" : 30, "type" : "String" },
      "Filler" : { "start" : 181, "length" : 30, "type" : "String" },
      "Ship To Address 1" : { "start" : 211, "length" : 55, "type" : "String" },
      "Ship To City" : { "start" : 266, "length" : 30, "type" : "String" },
      "Ship To State" : { "start" : 296, "length" : 6, "type" : "String" },
      "Ship To Postal Code" : { "start" : 302, "length" : 12, "type" : "String" },
      "Due Date" : { "start" : 314, "length" : 8, "type" : "Date", "format" : "yyyyMMdd" },
      "Employee Id" : { "start" : 322, "length" : 11, "type" : "String" },
      "Category Code" : { "start" : 333, "length" : 18, "type" : "String" },
      "Product Code" : { "start" : 351, "length" : 10, "type" : "String" },
      "Product Description" : { "start" : 361, "length" : 30, "type" : "String" },
      "Filler" : { "start" : 391, "length" : 13, "type" : "String" }
    }
  },
  "Mapper":{
    "Fields" : {
      "Category Code" : "Category",
      "Product Code" : "Product"
    }
  },
  "Writer":{
    "class" : "CSVWriter",
    "header" : true,
    "target" : "file://poitems.csv"
  }
}
```
In the above configuration file you can see the three main components configured; **Reader**, **Mapper**, and **Writer**. 

If the Mapper is omitted from the configuration, the default mapper will be used and the entire record will be written with the same field names as the source record.

# Engine Flow

The following diagram illustrates the basic flow of the Transform Engine:
[[/images/EngineFlow.png|alt=Coyote DX Transform Engine Flow]]

This is the operation of the `AbstractTransformEngine` and other engines may (and often do) operate differently.
