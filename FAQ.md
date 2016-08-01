#FAQ - Часто задаваемые вопросы

1. Что делать при возникновении ошибки **CaptchaNeededException**?

> При возникновении ошибки **CaptchaNeededException** вам нужно отлавливать эту ошибку в блоке **try ... catch** и выполнить этот же метод в блоке **catch** еще раз с параметрами капчи

***

2. Как сформировать вложение для сообщения?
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
2.1 Как сформировать вложение для сообщения из локального файла?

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