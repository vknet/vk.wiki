# FAQ - Часто задаваемые вопросы

## [Проблема отсутствия пакетов на полном фреймворке](https://docs.microsoft.com/ru-ru/nuget/reference/migrate-packages-config-to-package-reference)
***

## [Как добавить в проект логгирование?](https://github.com/vknet/vk/wiki/Logging)
***

## Для обновления на версию **1.30.2 - 1.32.0** необходимо сначала установить предварительную версию **NLog 4.5.0-rc05 или выше**. С версии **1.33.0** Установка происходит как обычно

***

## Что делать при возникновении ошибки **CaptchaNeededException**?

1. Реализовать интерфейс [ICapthaSolver](https://github.com/vknet/vk/blob/develop/VkNet/Abstractions/Core/ICaptchaSolver.cs) ([пример реализации интерфейса](https://github.com/cptch/.NetExample/blob/master/CptchCaptchaSolving/CptchCaptchaSolver.cs)) и пробросить реализацию в конструктор:
``` csharp
var api = new VkApi(LogManager.CreateNullLogger(), new CptchCaptchaSolver());
```

***

## Как отправить простое сообщение?  
```csharp
Api.Messages.Send(new MessagesSendParams
{
    UserId = 12345678, //Id получателя
    Message = "Message", //Сообщение
    RandomId = new Random().Next(999999) //Уникальный идентификатор
});
``` 
## Как сформировать вложение для сообщения?

``` csharp
var albumid = 123456789;
var photos = Api.Photo.Get(new PhotoGetParams
{
	AlbumId = PhotoAlbumType.Id(albumid),
	OwnerId = Api.UserId.Value
});
Api.Messages.Send(new MessagesSendParams
{
	Attachments = photos,
	Message = "Message",
	PeerId = Api.UserId.Value
});
```

***

## Как сформировать вложение для сообщения из локального файла?

```  csharp
// Получить адрес сервера для загрузки.
var uploadServer = Api.Photo.GetUploadServer(123);
// Загрузить файл.
var wc = new WebClient();
var responseFile = Encoding.ASCII.GetString(wc.UploadFile(uploadServer.UploadUrl, @"fullPathToImage.jpg"));
// Сохранить загруженный файл
var photos = Api.Photo.Save(new PhotoSaveParams
{
	SaveFileResponse = responseFile,
	AlbumId = 123,
        GroupId = 12345678,
});
Api.Messages.Send(new MessagesSendParams
{
	Attachments = photos,
	Message = "Message",
	PeerId = Api.UserId.Value
});
```

***

## Как загрузить документ как вложение для сообщения из локального файла?

``` csharp
// Получить адрес сервера для загрузки.
var uploadServer = Api.Docs.GetUploadServer(987654321);
// Загрузить файл.
var wc = new WebClient();
var responseFile = Encoding.ASCII.GetString(wc.UploadFile(uploadServer.UploadUrl, @"C:\Users\Raven\Downloads\https__vk_com_gif_fak.gif"));
// Сохранить загруженный файл
var photos = Api.Docs.Save(responseFile, "gif");
Api.Wall.Post(new WallPostParams
{
	Attachments = photos, Message = "Test", OwnerId = -123456789
});
```

***

## Загрузить картинку на сервер VK без сохранения на диск.
```csharp
private async Task<string> UploadImage(string url, byte[] data)
{
	using (var client = new HttpClient())
	{
		var requestContent = new MultipartFormDataContent();
		var imageContent = new ByteArrayContent(data);
		imageContent.Headers.ContentType = MediaTypeHeaderValue.Parse("image/jpeg");
		requestContent.Add(imageContent, "photo", "image.jpg");

		var response = await client.PostAsync(url, requestContent);

		return await response.Content.ReadAsStringAsync();
	}
}
```

***

## Загрузить файл на сервер VK без сохранения на диск.
```csharp
private async Task<string> UploadFile(string url, byte[] data)
{
    using (var client = new HttpClient())
    {
        var requestContent = new MultipartFormDataContent();
        var content = new ByteArrayContent(data);
        content.Headers.ContentType = MediaTypeHeaderValue.Parse("multipart/form-data");
        requestContent.Add(content, "file", "file.png"); 
        //Указываемое расширение должно соответствовать расширению загружаемого файла.
        //В данном примере показана загрузка png картинки.
        var response = await client.PostAsync(url, requestContent);
        return Encoding.Default.GetString(await response.Content.ReadAsByteArrayAsync());
    }
}
```
В данном примере в качестве документа отправляется png картинка, но аналогичным образом можно отправлять любой документ. Достаточно просто изменить расширение на необходимое вам.  
Данный способ является **универсальным** для любых типов файлов.  

***

## Загрузить документ(голосовое сообщение) для отправки в сообщения из массива байт.
Для загрузки из файла можно воспользоваться тем же методом, заранее прочитав все байты документа при помощи `File.ReadAllBytes(path)`

```csharp

/// <summary>
/// Загружает документ на сервер ВК.
/// </summary>
/// <param name="vkApi">Вк апи.</param>
/// <param name="data">Аттачмент, байты которого будут отправлены на сервер</param>
/// <param name="docMessageType">Тип документа - документ или аудиосообщение.</param>
/// <param name="peerId">Идентификатор назначения</param>
/// <param name="filename">Итоговое название документа</param>
/// <returns>Аттачмент для отправки вместе с сообщением.</returns>
public static async Task<MediaAttachment> LoadDocumentToChatAsync(VkApi vkApi, byte[] data,
    DocMessageType docMessageType, long peerId, string filename)
{
    var uploadServer = vkApi.Docs.GetMessagesUploadServer(peerId, docMessageType);

    var r = await UploadFile(uploadServer.UploadUrl, data);
    var documents = vkApi.Docs.Save(r, filename ?? Guid.NewGuid().ToString()); 

    if (documents.Count != 1)
        throw new ArgumentException($"Error while loading document attachment to {uploadServer.UploadUrl}");

    return documents[0];
}

/// <summary>
/// Загружает массив байт на указанный url
/// </summary>
/// <param name="url">Адрес для загрузки</param>
/// <param name="data">Массив данных для загрузки</param>
/// <returns>Строка, которую вернул сервер.</returns>
public static async Task<string> UploadFile(string url, byte[] data) {
    using (var client = new HttpClient()) {
        var requestContent = new MultipartFormDataContent();
        var documentContent= new ByteArrayContent(data);
        documentContent.Headers.ContentType = new MediaTypeHeaderValue("multipart/form-data");
        requestContent.Add(documentContent, "file", "audio.webm");

        var response = await client.PostAsync(url, requestContent);

        return Encoding.ASCII.GetString(await response.Content.ReadAsByteArrayAsync());
    }
}

```

## Как отправить сообщение с клавиатурой?  
Для примера используем простую клавиатуру с одной кнопкой, имеющей надпись "Привет":  
```csharp
var keyboard = new MessageKeyboard
{
    Buttons = new List<List<MessageKeyboardButton>>
    {
        new List<MessageKeyboardButton>
        {
            new MessageKeyboardButton
            {
                Action = new MessageKeyboardButtonAction
                {
                    Type = KeyboardButtonActionType.Text, //Тип кнопки клавиатуры
                    Label = "Привет", //Надпись на кнопке
                },
                Color = KeyboardButtonColor.Default //Цвет кнопки
            }
        }
    }
};
```
Для отправки данной клавиатуры нужно просто передать ее при отправке сообщения в свойстве Keyboard:    
```csharp
Api.Messages.Send(new MessagesSendParams
{
    UserId = 12345678, //Id получателя
    Message = "Message", //Сообщение
    Keyboard = keyboard, // Клавиатура
    RandomId = new Random().Next(999999) //Уникальный идентификатор
});
```
Подробную информацию о клавиатурах можно найти [здесь](https://vk.com/dev/bots_docs_3).  


## Как прикрепить карту к сообщению?  
```csharp
Api.Messages.Send(new MessagesSendParams
{
    UserId = 12345678, //Id получателя
    Message = "Message", //Сообщение
    Lat = 55.7531773, //Ширина
    Longitude = 37.6157659, //Долгота
    RandomId = new Random().Next(999999) //Уникальный идентификатор
});
```
Указав ширину и долготу, мы отправим пользователю сообщение с картой, на которой будет отмечена точка с данными координатами.  

## Решение по обходу блокировки API Audio https://github.com/hikiblade/VkNet.AudioBypass

## Реализация Callback https://github.com/atckun/VkNetCallbackTemplate