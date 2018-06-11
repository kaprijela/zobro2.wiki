**General description**

The data updates are downloaded over secure HTTP connection. The application uses hardcoded login credentials for the remote connection to the database server. This brings no security issues, because the user is allowed to make only read operations on server. Used database system also do not allow anonymous access.

Features we added require no information to be sent from the end device but, of course, require internet connection for updates download. 

**Required Android permissions**

Here is an explanation why this app requires certain permissions. This is mostly for security concerned users: 
- *storage access* is required by the PouchDB which stores all required texts and images
- *camera access* - the application is able to scan QR codes
- *full network access* is required for data updates
