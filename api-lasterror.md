The lasterror endpoint will return the error information for the last operation of a given endpoint and HTTP method combination.  It takes 2 query arguments, method and endpoint.

For example, this is retrieve the last DELETE operation for the policy-rules endpoint:

`curl -XGET http://<armada instance>/api/lasterror?method=delete\&endpoint=policy-rules`