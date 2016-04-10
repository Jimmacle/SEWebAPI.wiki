###GET /api/{key}/grid  
Returns information about the grid: name, block count, position, and rotation.

###GET /api/{key}/blocks  
Returns information for one or more blocks depending on the query parameters.  
?name: finds a block with the exact name (case insensitive).  
?search: finds all blocks with names matching the pattern (case insensitive).  
?id: finds a block with a matching id.  