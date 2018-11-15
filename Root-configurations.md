# Root Configurations

In this page you will be able to define the main configurations of the project.

![01-configs]

* File log will save all the logs into a file
* Console log will display all messages in the console
* Port is the port that the mock server should start
* Host: which host should the server be binding to
* Context: what is the preferred context. If you change the context to `foo` all urls will be under the context: `localhost:1234/foo`.
* You can also set the default context type that will be on the response

[01-configs]: images/configs/01-configs.png