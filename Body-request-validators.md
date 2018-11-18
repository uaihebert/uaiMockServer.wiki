# Validating the Request Body

It is possible to validate the request body in different ways:
![request-types]

Let us discuss here, how each way would behave:

* `VALIDATE_IF_PRESENT_ONLY`: we will only check if there is a request body present. It will not check its content
* `RAW_TEXT`: check executed against a String. It is something like `expectedBody == receivedBody`
* `JSON_VALIDATE_DEFINED_BODY_AGAINST_ALL_ATTRIBUTES_RECEIVED`: we check if all expected attributes are present. We also will check the values.
* `JSON_VALIDATE_ONLY_DEFINED_ATTRIBUTES_IN_BODY`: we check if all expected attributes are here. We will ignore if there are extra attributes
* `XML_BODY_WITH_STRICT_ATTRIBUTE_ORDER`: we check if the received XML have the same attribute order as expected
* `XML_BODY_WITHOUT_STRICT_ATTRIBUTE_ORDER`: we check the received values, but we do not check the attribute order
* `BY_REGEX`: We check if the Request body matches the expected regex

[request-types]: images/request-body-validation/request-types.png