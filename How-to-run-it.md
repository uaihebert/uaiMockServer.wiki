# How To Run as StandAlone

Install Java 8!

Download the latest jar and configuration file: <https://github.com/uaihebert/uaiMockServer/tree/master/dist>

To run:

* `java -jar uaiMockServer-X.X.X.Standalone.jar`.
* The Configuration file should be on the same folder by default.
  * You can have it in another place, just pass the file path as argument: `java -jar uaiMockServer-X.X.X.Standalone.jar PATH_TO_CONFIG_FILE`

There is a "hello world" request that comes with the default configuration file:
`http://localhost:1234/uaiMockServer/`. 

You can execute this request using the browser or with the command curl `curl http://localhost:1234/uaiMockServer/`. You will get the response:
`{'mockBody':{'title':'Hello World'}}`. A simple JSON that will show you that the server is up and running.