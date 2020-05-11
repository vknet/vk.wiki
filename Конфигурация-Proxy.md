## Пример:
``` C#
var serviceCollection = new ServiceCollection();
// Добавьте сконфигурированный HttpClient в ServiceCollection как Singleton
serviceCollection.AddSingleton(provider =>
{
    var httpClientHandler = new HttpClientHandler
    {
        Proxy = new WebProxy("127.0.0.1", 8888)
    };
    return new HttpClient(httpClientHandler);
});
// Передайте в конструктор VkApi serviceCollection
var vkApi = new VkApi(serviceCollection);
```
* ### [Документация](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient) HttpClient