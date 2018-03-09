This reader reads one or more records from a JSON formatted file.

## Configuration
The minimum configuration for a JsonReaderis a specification of the class and the source:

```JSON
"Reader" : {
	"class" : "JsonReader",
	"source" : "orders.json"
},
```

### Configuration Attributes

These are the configuration attributes supported by the component:

| Attribute | Values | Description |
|:---------:|--------|-------------|
| **class** | JsonReader| This is the name of the class the engine is to load for the reader.|
| **source** | URI or filename | The name of the file to read. |
| **selector** | text | The text is a filter which selects JSON nodes to be used as records. The text of `series.*.data.*` will select all the records in the `data` node which is contained in any node of the `series` nodes. See the Frame Selector page for more details.|
