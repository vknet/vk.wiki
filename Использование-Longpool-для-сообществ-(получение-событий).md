## **!!! Этот функционал доступен начиная с VkNet 1.76**
```c#
var longPool = new BotsLongPoolUpdatesHandler(new(_api, _groupId)
{
    // Вы можете сохранять Ts от последнего обработанного события и при перезапуске бота вставлять его сюда, чтобы ничего не пропустить.
    Ts = null,
    // Если вернуть в этой функции true, то получение событий будет приостановлено
    GetPause = () => false,
    // Сюда приходят критические ошибки, которые могут помешать получению событий. Рекомендуется отправлять их в логгер.
    OnException = (exception) => 
    {
        // TODO Отправлять ошибку в логгер
    },
    // Сюда приходят ошибки, при которых получение событий продолжит работать стабильно.
    OnWarn = (exception) =>
    {
        switch (exception)
        {
            case PublicServerErrorException:
            case HttpRequestException:
            case SocketException:
            {
                // Игнорируем ошибки, связанные с интернетом или сервером ВКонтакте
                return;
            }
            default:
            {
                // TODO Отправлять ошибку в логгер
                return;
            }
        }
    },
    // Сюда приходят все события
    OnUpdates = (e) =>
    {
        // Отделяем GroupUpdate от Exception
        var updates = new List<GroupUpdate>();

        foreach (var updateEvent in e.Updates)
        {
            if (updateEvent.Update != null)
            {
                updates.Add(updateEvent.Update);
                continue;
            }

            if (updateEvent.Exception == null)
            {
                continue;
            }

            // Тут бывает ошибка сериализации JSON, если ВК пришлёт что-то странное.
            // TODO Отправлять ошибку в логгер
        }

        if (!updates.Any())
        {
            // если событий нет
            return;
        }

        // Дальше, например получаем новые сообщения. Тут уже зависит от вашей задачи.
        var newMessages = updates.Where(x => x.Instance is MessageNew)
            .Select(x => x.Instance as MessageNew);
        // TODO Обработать полученные события
    }
});
// Запускаем слежение за событиями
await longPool.RunAsync();
```