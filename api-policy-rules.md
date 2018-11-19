The api/policy-rules endpoint implements access to policy rule information in the Blackduck instances.

The following HTTP methods are implemented:

* **GET** - Retrieve policy rule information
* **POST** - Create a policy rule
* **DELETE** - Delete a policy rule

A GET request to the api/policy-rules endpoint will return all policy-rules in all Blackduck instances.  It is possible to retrieve information for a single policy-rule by performing a GET request to api/policy-rules/{ID} where {ID} is a policy rule identifier from a Blackduck instance.

A POST request to the api/policy-rules endpoint will create a policy rule in all Blackduck instances.  See the Blackduck API documentation for the details of this request.  The Blackduck API documentation can be found at any Blackduck instance by browsing to:

\<blackduck instance\>/api.html

A DELETE request to the api/policy-rules/{ID} will delete the policy will with the identifier {ID} from whichever Blackduck instance has a policy rule with that identifier.