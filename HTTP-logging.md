## Default logs

When `.withHttpLogs()` is used, some default HTTP logs are produced and written to the standard output stream. The current logging setup is based on [_Tinylog_](https://tinylog.org/v2/).

The information logged are safe, that is not including sensitive information. 

The following details are shown: 
- Idempotency-Key;
- HTTP method;
- URL;
- HTTP headers.

Below a sample of the default logs: 
```shell
    TRACE: [HTTP|74c905d7-c370-4786-8377-23468a49eb97] --> POST https://auth.truelayer-sandbox.com/connect/token headers=[accept-encoding=gzip, connection=Keep-Alive, content-length=128, content-type=application/x-www-form-urlencoded, host=auth.truelayer-sandbox.com, idempotency-key=74c905d7-c370-4786-8377-23468a49eb97, user-agent=truelayer-java/0.4.11]
    TRACE: [HTTP|74c905d7-c370-4786-8377-23468a49eb97] <-- 200 POST headers=https://auth.truelayer-sandbox.com/connect/token
    TRACE: [HTTP|55768f9b-dd4c-494c-bc6c-9724de93dc8c] --> POST https://api.truelayer-sandbox.com/payments headers=[accept-encoding=gzip, authorization=***, connection=Keep-Alive, content-length=456, content-type=application/json; charset=UTF-8, host=api.truelayer-sandbox.com, idempotency-key=55768f9b-dd4c-494c-bc6c-9724de93dc8c, tl-signature=eyJ0bF9oZWFkZXJzIjoiSWRlbXBvdGVuY3ktS2V5IiwidGxfdmVyc2lvbiI6IjIiLCJhbGciOiJFUzUxMiIsImtpZCI6ImMxZGIyYWNiLTgxNjgtNGIwMS1iNjQ5LTFkZjM5YmUwOTliMiJ9..ARdeAtcyXA5HU7mYutv90my9TRJB2F35su_ZQG8JZEJ-g20O21CLwcDieoBoksvdjfcR0-zidj-AUcU2pA-eb2dfAZOyXTkuTVzNafsb95_9NAk5CmqO_90eOY2EaqJKJNx1ZiIUA1dDM0VA2iyKeAplWzTC7uRSJzOw0Ugjoxi4oMNC, user-agent=truelayer-java/0.4.11]
    TRACE: [HTTP|55768f9b-dd4c-494c-bc6c-9724de93dc8c] <-- 201 POST headers=https://api.truelayer-sandbox.com/payments
```

## Custom setup

The current logging setup is not really meant to be extended with custom configuration. Nonetheless, it can be **partially** customized leveraging [_Tinylog_ configuration options](https://tinylog.org/v2/configuration/).

The library default configuration is described on [this properties file](https://github.com/TrueLayer/truelayer-java/blob/main/src/main/resources/tinylog.properties).

Please note that the current log level and message format can't be customized.

### Logging to a file 
For instance to redirect the output of the library logs onto a file rather than standard out, you can define the following `tinylog.properties` file into the `resources` directory of your project. 

```
writer_tl_java_http = file
writer_tl_java_http.file = /Users/andreadilisio/Documents/TrueLayer/Projects/truelayer-java/examples/quarkus-mvc/log.txt
writer_tl_java_http.tag = HTTP
writer_tl_java_http.format = {level}: [{tag}|{context: Idempotency-Key}] {message}
```

The above will **override** the library defaults.
