## What is an `HTTP Logging Interceptor`
* The HTTP Logging Interceptor is an interceptor that helps to log all the HTTP requests that are being sent to the server. 
* It also can log all the responses that are sent from the server to the application.

## How useful is HTTP logging interceptor
* It is helpful in debugging the application on network-related issues when building the application.

## What is `RedactHeader` in HTTP logging interceptor. 
* This is the ability to remove certain information from logging in to the terminal.
* For example, we can remove the API key getting logged if it is sent in a request to the server.

## Add the entry in gradle
```gradle
implementation "com.squareup.okhttp3:logging-interceptor:4.9.0"
```

## Example 

* Add the code 
```kotlin
 val loggingInterceptor = HttpLoggingInterceptor { message -> Timber.tag("OkHttp").d(message) }
      loggingInterceptor.level = HttpLoggingInterceptor.Level.BODY
      loggingInterceptor.redactHeader("x-amz-cf-id")
```

* And add it while building the `okhttp` client
```kotlin
object OkHttpProvider {

  // Timeout for the network requests
  private const val REQUEST_TIMEOUT = 3L

  private var okHttpClient: OkHttpClient? = null

  fun getOkHttpClient(context: Context): OkHttpClient {
    return if (okHttpClient == null) {
      val loggingInterceptor = HttpLoggingInterceptor { message -> Timber.tag("OkHttp").d(message) }
      loggingInterceptor.level = HttpLoggingInterceptor.Level.BODY
      loggingInterceptor.redactHeader("x-amz-cf-id")

      val okHttpClient = OkHttpClient.Builder()
          .readTimeout(REQUEST_TIMEOUT, TimeUnit.SECONDS)
          .connectTimeout(REQUEST_TIMEOUT, TimeUnit.SECONDS)
          .addInterceptor(loggingInterceptor)
          .build()
      OkHttpProvider.okHttpClient = okHttpClient
      okHttpClient
    } else {
      okHttpClient!!
    }
  }
}
```
