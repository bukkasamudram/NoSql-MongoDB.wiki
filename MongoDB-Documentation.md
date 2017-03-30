## Difference between find and findOne

- find returns n number of documents as cursor where as findOne returns single document. Off course this difference is very basic and main functionality of these commands.

- A find query returns a cursor, it is basically the no-operation scenario, while findOne fetch the first document occurred in a results and closes the cursor.

- findOne is logically equals to find().limit(1), but there is a difference in execution and performance. findOne is a server side command where as find().limit(1) is a client side command. the find command with limit runs faster than findOne().
