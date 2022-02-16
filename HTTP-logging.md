# HTTP logging

## Default logs

When `.withHttpLogs()` is used, some default HTTP logs are produced and written to the standard output stream. The current logging setup is based on [_Tinylog_](https://tinylog.org/v2/).

The information logged are safe, that is not including sensitive information. The following details are shown: 
- Idempotency-Key;
- HTTP method;
- URL;
- HTTP headers;
- Responses in JSON format only in case of HTTP errors.

Below a sample of the default logs: 
```shell
    TRACE: [HTTP|de633215-8f07-4796-b330-4a92ca06a010] --> POST https://auth.truelayer-sandbox.com/connect/token headers=[accept-encoding=gzip, connection=Keep-Alive, content-length=128, content-type=application/x-www-form-urlencoded, host=auth.truelayer-sandbox.com, idempotency-key=de633215-8f07-4796-b330-4a92ca06a010, user-agent=truelayer-java/DEVELOPMENT]
    TRACE: [HTTP|de633215-8f07-4796-b330-4a92ca06a010] <-- 200 https://auth.truelayer-sandbox.com/connect/token headers=[accept-encoding=gzip, connection=Keep-Alive, content-length=128, content-type=application/x-www-form-urlencoded, host=auth.truelayer-sandbox.com, idempotency-key=de633215-8f07-4796-b330-4a92ca06a010, user-agent=truelayer-java/DEVELOPMENT] error=null
    TRACE: [HTTP|3f3bf1d1-e035-4d80-b8ea-56945d7d5b97] --> POST https://api.truelayer-sandbox.com/payments headers=[accept-encoding=gzip, authorization=***, connection=Keep-Alive, content-length=456, content-type=application/json; charset=UTF-8, host=api.truelayer-sandbox.com, idempotency-key=3f3bf1d1-e035-4d80-b8ea-56945d7d5b97, tl-signature=eyJ0bF9oZWFkZXJzIjoiSWRlbXBvdGVuY3ktS2V5IiwidGxfdmVyc2lvbiI6IjIiLCJhbGciOiJFUzUxMiIsImtpZCI6ImMxZGIyYWNiLTgxNjgtNGIwMS1iNjQ5LTFkZjM5YmUwOTliMiJ9..AX8j_tG6higtviWVRlzzsd4Do_4iXruSxeLheNVAF9eCS6QJZEBlcVmCqHR989qDQuielMsqopktOA6NdEXpGGaMAMTJv_0sR0vq6HiakSN9YK9ZBretxR4EqDp7RIP7mwVyB4CtJEOCUuBtktLXSYu3B_8nm_TTCYEfVA3e78Gr3cje, user-agent=truelayer-java/DEVELOPMENT]
    TRACE: [HTTP|3f3bf1d1-e035-4d80-b8ea-56945d7d5b97] <-- 201 https://api.truelayer-sandbox.com/payments headers=[accept-encoding=gzip, authorization=***, connection=Keep-Alive, content-length=456, content-type=application/json; charset=UTF-8, host=api.truelayer-sandbox.com, idempotency-key=3f3bf1d1-e035-4d80-b8ea-56945d7d5b97, tl-signature=eyJ0bF9oZWFkZXJzIjoiSWRlbXBvdGVuY3ktS2V5IiwidGxfdmVyc2lvbiI6IjIiLCJhbGciOiJFUzUxMiIsImtpZCI6ImMxZGIyYWNiLTgxNjgtNGIwMS1iNjQ5LTFkZjM5YmUwOTliMiJ9..AX8j_tG6higtviWVRlzzsd4Do_4iXruSxeLheNVAF9eCS6QJZEBlcVmCqHR989qDQuielMsqopktOA6NdEXpGGaMAMTJv_0sR0vq6HiakSN9YK9ZBretxR4EqDp7RIP7mwVyB4CtJEOCUuBtktLXSYu3B_8nm_TTCYEfVA3e78Gr3cje, user-agent=truelayer-java/DEVELOPMENT] error=null
```

## Custom setup

The current logging setup is not really meant to be extended with custom configuration. Nonetheless, it can be partially customized leveraging [_Tinylog_ configuration options](https://tinylog.org/v2/configuration/).
The library default configuration is described on [this properties file](https://github.com/TrueLayer/truelayer-java/blob/main/lib/src/main/resources/tinylog.properties).