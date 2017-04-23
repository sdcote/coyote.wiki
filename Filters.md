Coyote DX Filters remove data from the processing stream. If the (working) [[DataFrame]]  matches the filter, it will be removed from the transaction context which will cause the rest of the processing to be skipped.

Filters are components which are passed the records immediately after reading and are intended to remove data from the transaction context (via the working frame) to reduce processing on the other components.

Since they are run before other components, filters have the chance to see all data in the context and perform processing before any transformation activities occur. This opens the possibilities for filters to perform more than just removing data from the processing stream, they may be used to perform analysis on the data and generate auditing records. Although this is not strictly the purpose of the filter, some have written filters to do far more than their intended purpose. This is *not* best practice, however and such processing is best performed elsewhere (e.g. [[Listeners]]).

If there are no filters defined, then all the records will be passed along the chain.

If there are filters defined, then each of the filters will have the opportunity to run.

It is possible for an early exit from the filters; a filter can cause the engine to exit the sequential loop through the remaining filters. Such is the case with the [[Accept Filter]]. If a transform context matches its condition, the transaction context is immediately accepted and the remaining filters are processed. The same is true for the [[Reject Filter]]. Because of this, it is best to place a "catch-all" filter at the bottom of the list to perform a default "acceptance"  or "rejection" of the context based on the nature of the data expected.

The following  filters section will reject all transaction contexts with a working frame containing a field named "Record Type" with a case insensitive value match of "PO":
```JSON
"Filters": {
  "Accept": { "Condition": "match(Working.Record Type,PO)" },
  "Reject": { }
},
```
If it is known that only two record type values will be encountered (e.g. "PO" and "LN") the same effect can be achieved with the following filter configuration:
``` JSON
"Filters": {
  "Reject": { "Condition": "match(Working.Record Type,LN)" },
  "Accept": { }
},
```
The above will accept all records *unless* it is a record type of "LN". This means any bad data  (e.g. record type of "IT") will also be processed.