## Design decisions
### What to import
For both iMapping and DenkWerkZeug, we offer a selection tree. We 
* import selected subtrees,
* import relations to/from unselected nodes in yellow
* and include their hierarchical "ancestry" in pale color
(see expandable relations below).
From DWZ, import relations to/from unselected nodes only if they are not 1:n.

### Hierarchies and expandable relationships
For both other think tools, we had to decide how to map the hierarchies because they  are not the focus of MyTool

For DenkWerkZeug, we consider a relationship as expandable if it is derived 
* by sub/superType or inverse,
* from hasDetail, or from hasTagMember or has Term.
For importing from DWZ, we do not consider any relationships as expandable, all are mapped to "is related".

For iMapping, we have to "fuse" some items with their headings into a single MyTool node's detail and label. This is done if
* it is a single child,
* and its parent's text is not very long, and 
* it is not a parent itself; and
* its own detail is very short.

Conversely on exporting, we split a node if
* detail is not very short
* and not identical to label


