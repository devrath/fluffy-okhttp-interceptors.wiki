## What is an OkHttp interceptor
* OkHttp is a mechanism that helps you `monitor` and re-write network calls.

## How OkHttp interceptor works
* In the image below we can see that a call is sent from the application **`->`** Then it is received by the interceptor and modified **`->`** Then further modified call is received at the server.

<p align="center">
  <img src="https://github.com/devrath/fluffy-okhttp-interceptors/blob/main/assets/interceptor1.png">
</p>

## Chaining OkHttp interceptor
* We can chain multiple interceptors and modify the request
* Order of the chaining is important
* Okhttp keeps a list of interceptors and processes them in the same order in which they are added

<p align="center">
  <img src="https://github.com/devrath/fluffy-okhttp-interceptors/blob/main/assets/interceptor2.png">
</p>