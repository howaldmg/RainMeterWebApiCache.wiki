# Current Functionality #

It looks like the Parent/Child Example might be the closest to how the webparser.dll works.

It seems like there is a parent webparser that makes the query and stores the results in a list of strings.  Child measures will reference the parent with an index into the list of stored string indexes in the parent.

For example: 

1) MeasureA queries a webapi with a regex to select segments of the return string.  
2) Measure1 references MeasureA with an index looking for one of the results that MeasureA got from its query.  
3) Measure2 references MeasureA with an index looking for one of the results that MeasureA got from its query.
.
.
.
and so on.

MeasureA is the only measure doing any heavy calls to the web.  It likely only keeps a cache in memory.  There was some vague mention about it only updating when the web api call returned something different, but it does appear to still hit the website every update.

# Target Functionality #

This is subject to change, but we'll start with the parent/child approach and try to do something similar with the regex parsing.

Interestingly though, for specific applications, the regex and indexing could be skipped entirely and concrete names could be used.  The plugin would know the format and content of the webapi data and simply store the values in members on the measure that could be retrieved by child measures.  If the regex gets too ugly, this could be an alternative approach.  I'm not sure that it could be 'generesized' by allowing the parent to specify what data members to look for, but this is just something to think about for later.  The regex approach should suffice for now.