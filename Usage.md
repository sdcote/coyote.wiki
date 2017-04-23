# Command Line
The toolkit comes with a [loader](https://github.com/sdcote/coyotedx/blob/master/src/main/java/coyote/dx/Loader.java) which allows you to make calls similar to the following:
```
java -jar CoyoteDX-X.X.jar engine.json
```
This will load and run the default transformation engine with the configuration specified in the `engine.json` file.

###Loader Configuration
It is possible to use a properties file to load additional system properties into the runtime. The [[cdx.properties]] file will load data into the system properties for your component to use at runtime.

The `Loader` will check several locations for the file and each time it is found it is loaded and over-rides any previously set system properties.

# Code

It is possible to use the engine programmatically:
```java
// Get the reference to the file which contains our transformation engine 
// configuration
File cfgFile = new File( "engine.json" );

if ( cfgFile.exists() && cfgFile.canRead() ) {

  // have the Engine Factory create a transformation engine based on the
  // configuration in the file
  TransformEngine transform = TransformEngineFactory.getInstance( cfgFile );

  // run the transformation 
  try {
    transform.run();
  } catch ( Exception e ) {
    log.error( "Problems running batch job: {}", e.getMessage() );
  } finally {
    try {
      transform.close();
    } catch ( IOException e ) {
      log.error( "Problems closing batch job: {}", e.getMessage() );
    }
  }
} else {
  System.err.println( "Cannot read " + cfgFile.getAbsolutePath() );
}
```
The above example passes a file reference to the `TransformEngineFactory`, but it also supports a `String` argument which contains the JSON configuration for the engine.

