# Creating your first request

To add a request is super simple.

First, access the GUI. By default this is the configuration url: <http://localhost:1234/uaiGui/index>.

![01-overview]

This page should be displayed for you now. Click on the create new button and you will see this dialog:

![02-dialog]

## Request

So, let us talk about the request first. After that we will see the response.

### Blue box

Let us talk about this dialog. 

The first blue box shows where this file will be persisted. You could have several files, that is why this information is displayed.

### Route Project

You can separate your requests into Projects. With projects you can filter on the `Routes` page which requests you want to see.

### Request Data

This section is where you should write the basics of your request. Everything configuration here matters if you want to be sure that your request will be replied correctly.

![03-request-data]

About this image:

* You can give a name to your request, e.g.: list all products or simulates a timed out request
* Next you should choose the HTTP method that you want to set up for your request. So far is supported: OPTIONS, GET, HEAD, POST, PUT, DELETE, TRACE
* On the Path you should type what endpoint should be created. There is a small hint below should what is the full url that you should call. Notice also that there is a context name `uaiMockServer`. This can be configured on the `Root Configurations` menu
* Descriptions is a free text are that you can input any observations about the request
* Content Type. This is what Content-Type should the server expect. This is a very important configuration because you could create two routes with the same Path but different ContentType.
* Hold the Request in Milli is useful if you to test a timeout or slow response
* If you want the request body to be required, mandatory, just the check the last check box on this section. ([Click here to see more about body validation](Body-request-validators))

### Header List and Query Param list

Both of them has the same kind of inputs and behavior.
![04-header-query-param-list]

You can set the name of the header, if it is required and the expected value - that could be a list or single value.

Now, what if you want to make sure that the header/query_param is coming but you do not care to the value? (like a timestamp or request token)

You can press the button "Use Wild Card". This will overwrite the the current value and add an wild card value: `UAI_*`. With this wild card we will check if there is a value present, no matter which value.

## Response

The response area is simpler. It will just return whatever your want.
![05-response-data]

* Status Code: the status number that you wanted to be returned
* ContentType: what will be returned.
* It may or may not have a body
  * If you check the options use result as file, you will need to point a valid file path with the data to be returned. This is useful for huge JSONs.

### Response Headers

![06-response-headers]

In the area you can set the headers that should be returned.

[01-overview]: images/routes/01-overview.png
[02-dialog]: images/routes/02-dialog.png
[03-request-data]: images/routes/03-request-data.png
[04-header-query-param-list]: images/routes/04-header-query-param-list.png
[05-response-data]: images/routes/05-response-data.png
[06-response-headers]: images/routes/06-response-headers.png