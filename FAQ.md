#FAQ - Часто задаваемые вопросы
* Для обновления на версию **1.30.2 - 1.32.0** необходимо сначала установить предварительную версию **NLog 4.5.0-rc05 или выше**. С версии **1.33.0** Установка происходит как обычно
* Что делать при возникновении ошибки **CaptchaNeededException**?

> При возникновении ошибки **CaptchaNeededException** вам нужно отлавливать эту ошибку в блоке **try ... catch** и выполнить этот же метод в блоке **catch** еще раз с параметрами кап
чи

* Как сформировать вложение для сообщения?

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

* Как сформировать вложение для сообщения из локального файла?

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
	AlbumId = 123
});
Api.Messages.Send(new MessagesSendParams
{
	Attachments = photos,
	Message = "Message",
	PeerId = Api.UserId.Value
});
```

* Как загрузить документ как вложение для сообщения из локального файла?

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

* Загрузить картинку на сервер VK без сохранения на диск. (файл по аналогии)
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