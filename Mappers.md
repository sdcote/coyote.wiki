This component is responsible for building the _**target frame**_ out of the [[Working Frame]] in a particular [[Transaction Context]]. It is the target frame which is written by the [[Writers]] in a [[Transform Engine]].

Mappers allow the marshaling of data with different naming. This is useful if a field is named one thing in the source system but needs to be name something else in the target system.

The order of fields are also controlled by the mappers. The order specified in the mapper configuration is the resulting order the fields will appear in the target frame.

Not all the fields in the [[Working Frame]] need be present in the target frame. Normally only a subset of [[Working Frame]] fields are mapped  so the [[Writers]] only write the required fields.

### Configuration
Mappers normally contain a "source to target" configuration convention where the mapper contains a `fields` section with a list of name value pairs where the name represents the name of the working field and the value represents the name of the target field. The following is a real life configuration of a mapper used in performance testing a ReST-ful web service where thousands of records were read from a CSV, mapped to the appropriate named field, and written with a `WebServiceWriter`:

```JSON
"Mapper": {
  "fields": {
    "description": "short_description",
    "caller": "caller_id",
    "item": "cmdb_ci",
    "urgency": "urgency",
    "impact": "impact",
    "group": "assignment_group"
  }
}
```
In this configuration, the working frame field of `description` is mapped to the target frame field `short_description` resulting in the value of `description` field being written by the writer with a field name of `short_description`. It will also be the first of 6 fields written.

The above configuration is for the `DefaultMapper` but should work for any Mapper which extends the `AbstractMapper` class.