#Configure malache2


First, let's see the /conf.js

```javascript
var fs=require("fs");
module.exports={maxPostSize: 1024*1024*100,
                domains: {"127.0.0.1:8081": "sites/test",
                          "cnctug0it004d:8081": "sites/test"},
                template: "xml",
                port: 8080,
                httpsPort: 8081,
                https: true,
                handlerLength: 5,
                scriptTimeout: 10,			//seconds
                sessionTimeout: 1000*60*10,		//million seconds
                sharerPort: 8089,
                active: "ajs",
                tls:{key: fs.readFileSync('./ca/server.key'),
                     cert: fs.readFileSync('./ca/server.crt')}};
```

##maxPostSize
This column is a number, which specify how many bytes clients will be allowed to send to server per request.

##domains
This is an object, that specify the domains and site files.

##template
This will be discard in the future version.


##port
This column specify the port that malache http part runs on.


##httpsPort
This column specify the port that malache https part runs on.


##https
Boolean, if it is set as true, you have to execute malache2tls.js. And malache will run on the port as httpsPort set.


##handlerLength
You know, malache based on multi-process. so, this column specify how many processes that malache will use.



##scriptTimeout
how long will a activitie will be invalid if it is out of control.
many out controls caused by dead loop. watch it.



##sessionTimeout
how long will a session be invalid.



##sharerPort
an internal use port, but yes, malache will occupy it.



##active
This one will be discard in future version.


##tls
https certification option, go see TLS on node's doc.



