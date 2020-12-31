```csharp
public static Uri DecodeAudioUrl(this Uri audioUrl)
{
    var segments = audioUrl.Segments.ToList();

    segments.RemoveAt((segments.Count - 1) / 2);
    segments.RemoveAt(segments.Count - 1);

    segments[segments.Count - 1] = segments[segments.Count - 1].Replace("/", ".mp3");

    return new Uri($"{audioUrl.Scheme}://{audioUrl.Host}{string.Join("", segments)}{audioUrl.Query}");
}
//...
audio.Url.DecodeAudioUrl();
```

Если у вас есть вопросы по данному методу, пишите их [сюда](https://github.com/vknet/vk/discussions/1100)

Для связи с [разработчиками](https://github.com/vknet/vk/wiki/Вопросы-разработчикам)