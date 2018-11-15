# Deep look into a received request

For every request that uaiMockServer receives, if no route as a match, a 500 error will be returned.

But, how could you know if what you send was correct? Or what are the parameters that are you really sending?

That is why we have this Log page:
![01-log-page]

> sorry for the menu not being highlighted. I just noticed this small bug. >__<

Here you can see for every request that arrives: the time, the IP of whom requested it, the returned response code and if returned as expected.

![02-show-requests-log]

In this image you can see two requests. The first one received a request on an expected route. That is why it is green.

The second request did not match any configured route. So, we do return a 500. But, what is wrong? How could you know? Just click on the request:

![03-request-error]

We have 3 blocks of information per request:

* Request Data: here you see every thing that we received. path, method, content type, etc.
* Response Set: what was replied to the request
* uaiMockServerLog: every step make in this mockServer is printed on the log. Here, you can see every step. For example, you will see that there is a message like: `[INFO] Found [0] route(s) for the requested METHOD_URL [GET_/uaiMockServer/abc]`. This indicates that the invoked URL is not configured in the server.

[01-log-page]: images/log/01-log-page.png
[02-show-requests-log]: images/log/02-show-requests-log.png
[03-request-error]: images/log/03-request-error.png
