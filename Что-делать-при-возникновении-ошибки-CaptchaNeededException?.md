1. Реализовать интерфейс [ICapthaSolver](https://github.com/vknet/vk/blob/develop/VkNet/Abstractions/Core/ICaptchaSolver.cs) ([пример реализации интерфейса](https://github.com/cptch/.NetExample/blob/master/CptchCaptchaSolving/CptchCaptchaSolver.cs)) и пробросить реализацию в конструктор:
``` csharp
var api = new VkApi(LogManager.CreateNullLogger(), new CptchCaptchaSolver());
```

Для связи с [разработчиками](https://github.com/vknet/vk/wiki/Вопросы-разработчикам)