Restcountries over HTTPS
========================

restcountries.eu [does not provide an ssl/tls endpoint yet](https://twitter.com/tdutrion/status/581672191265239040). If you want to use it in production, and therefore requires an https connection, you can use the following tutorial.

A third-party service, named [mashape](https://www.mashape.com/), allows us to query the api over https, but requires an account and a key. It is free for querying apis ([mashape pricing](https://www.mashape.com/pricing)).

Procedure
---------

1. Create an account: [mashape registration](https://www.mashape.com/register). This step requires an email confirmation.
2. Once confirmed, go in `explore` and [search for `fayder/rest-countries`](https://www.mashape.com/explore?query=fayder%2Frest-countries). This will give you both versions of the API:
    * REST API 0.10.x: [restcountries v0 on mashape](https://www.mashape.com/fayder/rest-countries-v0), [documentation](https://github.com/fayder/restcountries/wiki/API-0.10)
    * REST API 1.x: [restcountries v1 on mashape](https://www.mashape.com/fayder/rest-countries-v1), [documentation](https://github.com/fayder/restcountries/wiki/API-1.x.x)
3. On the selected version mashape page, in the endpoint section, select `+ Create new application` and set an application name.
4. Follow mashape instructions for your API requests.

Remarks
-------

* This strategy is not fit for calling the API from a frontend project, as it requires a private key, which can not be stored securely in Javascript for example. However, mashape does not seem to have specific quota allowance on this API, and your key is specific to only one application, so it can still work.
* It is possible to add the [API key in the query string instead of headers](http://docs.mashape.com/auth-settings#query-parameters).

