Within a [[Transaction Context]] there are two [[DataFrames|DataFrame]]. The first is the [[Source Frame]] which represents the original record read in by the [[Reader|Readers]] and the second is the Working Frame which is used and modified by the other components in the framework. After all processing is completed, it is the Working Frame which is written by the [[Writers]].

The Working Frame starts out as an exact clone of the [[Source Frame]]. As the containing [[Transaction Context]] is passed along to the various components in the [[Transform Engine]] it is the Working Frame with is transformed. 

Only the Working Frame is expected to be processes. the [[Source Frame]] should only be queried for original values and never modified.

Each component takes its turn and transforming the Working Frame, therefore the order in which components are defined in the [[Transform Engine]] is important. Once component may expect a particular field in the Working Frame to be all capitalized letters so a [[Transform|Transforms]] must be configured to capitalize the field first.

In short, the Working Frame is the working copy of the [[DataFrame]] being processed.