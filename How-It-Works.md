Of course, it's under node.js.

## START UP
In malache2.js, it start up a process named sharer which is a process to provide communication filter.
After malache2.js started, it reads conf.js as a configuration to set up the server like listening on some ports.
Sharer.js is a process to provide a pipe for message communication between processes, it is used for implementation of the filter named Application in IIS.
Dispatcher.js will create numbers of Shadow.js and to decide which connection is sending to which instance of Shadow.js.
With Shadow.js, we can make sure that some dead loop will not make the whole server crash.


## Connect/Request
When a connect comes, malache2.js make it into a Connection object.
Connection class will read once the connection, and then throw it to Dispatcher.js.
Dispatcher will throw the connection to one instance of Shadow according to the MalacheSessionID column of cookie.




## About HTTPS
Https (malache2tls.js) is a shell of malache2.js, it provides https connections.
When it set up, http will not be visited for foreign address, only malache2tls.js will connect it.