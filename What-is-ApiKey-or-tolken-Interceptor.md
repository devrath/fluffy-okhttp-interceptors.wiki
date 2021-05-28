## What is an API key Interceptor
* There is no such special thing as `ApiKey` or `tolken` Interceptor.
* We customize the interceptor in such a way 

## Use case 
* Suppose in every API request we want to pass an auth token to the server in the header.
* We need not have to pass while creating every API request.
* Instead of it we can pass it in a custom interceptor 

## Example 
```kotlin
class ApiKeyInterceptor: Interceptor {

    private val apiKeyQueryParameterKey = "api_key"

    override fun intercept(chain: Interceptor.Chain): Response {
        val originalRequest = chain.request()
        val originalUrl = originalRequest.url

        val url = originalUrl.newBuilder()
            .addQueryParameter(apiKeyQueryParameterKey, BuildConfig.THE_MOVIE_DB_API_TOKEN)
            .build()

        val newRequest = originalRequest.newBuilder()
            .url(url)
            .build()

        return chain.proceed(newRequest)
    }
}
```
* Add the object while creating the `okhttp` request 
```kotlin
val okHttpClient = OkHttpClient.Builder()
.readTimeout(REQUEST_TIMEOUT, TimeUnit.SECONDS)
.connectTimeout(REQUEST_TIMEOUT, TimeUnit.SECONDS)
.addInterceptor(ApiKeyInterceptor()) 
```