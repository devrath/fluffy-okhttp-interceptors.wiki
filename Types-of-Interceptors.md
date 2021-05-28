## What are the different types of Interceptors
There are two types of interceptors 
* Application Interceptors
* Network Interceptors

<p align="center">
  <img src="https://github.com/devrath/fluffy-okhttp-interceptors/blob/main/assets/interceptorstypes.png">
</p>

| **`Application Interceptors`** | **`Network Interceptors`** |
| -- | -- |
| The application interceptors are the type of interceptors that are found between the application and the `okhttp module`. | The network interceptors are the type of interceptors that are found between the `okhttp module` and `remote server`.|
| They are not concerned with the intermediate responses and focus on the final response sent to the application. | They are concerned with the intermediary responses from the time of application making the call and receiving the final response. |