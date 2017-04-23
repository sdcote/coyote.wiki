# Context

There are two contexts in the Coyote DX job: Transform Context which allows all components to share data over the life of the job, and the Transaction Context which contains data relating to the current record transform. There is only one Transform Context per job  and there is a Transaction Context for each record which is read in.

### Persistent Context
It is possible to persist context data between runs. By specifying a `PersistentContext` in the job configuration, the Job will read in the data from a context file within the jobs directory and use that data for the Transform context.

Any transform Data specified in the configuration will over-write this data so editing this file may not guarantee these values will be used in the context. All that is needed to use a persistent context is the following in your configuration file:
```JSON
"PersistentContext": { },
```
One feature of the Persistent Context is the ability to track the number of times the job has been run. Each time the context is opened (at the beginning of a job run) the `RunCount` value is incremented. It is possible to use this run counter in the naming of output files to ensure separation between runs. Like other values in this context, it is possible to edit this value before the job is run to achieve deterministic results.

When deleting elements from your context configuration, they must be manually removed from the context file in the job directory as those values are persisted.

It is possible to specify your own attributes in the persistent context:

```JSON
"PersistentContext" : {
	"filename": "out[#$RunCount|0000000000000#].csv"
},
```
In the above example example the context will always have the attribute of "filename" saved in the context. In this example it will use the value of the `RunCount` attribute formatted in a zero-padded string of 14 characters. The first time it runs the "filename" attribute will contain "out00000000000001.csv. The next time it runs, the "filename" will be "out00000000000002.csv" and so on.