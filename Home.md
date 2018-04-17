1. Subscribe to the import queue specified by environment variable **QUEUE_NAME**
1. Check the blob state after a record is received: **GET /blobs/{id}**. Exit if the state is **ABORTED**
1. After a record has been imported call: **POST /blobs/{id} with op=recordProcessed**