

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
Так же есть построитель клавиатур который предоставляет удобный Fluent интерфейс
```csharp
var keyboard = new KeyboardBuilder()
                .AddButton("Подтвердить", "btnValue", KeyboardButtonColor.Primary)
                .SetInline(false)
                .SetOneTime()
                .AddLine()
                .AddButton("Отменить", "btnValue", KeyboardButtonColor.Primary)
                .Build();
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

Как работать с **payload** кнопок:
```csharp
// У нас есть данная клавиатура, которую мы отправим с сообщением (см.выше):
var keyboard = new KeyboardBuilder()
                .AddButton("Привет", "hello", KeyboardButtonColor.Primary) // "hello" является полезной нагрузкой (payload)
                .SetInline(false)                                                  
                .Build();

// Воспользуемся обработчиком сообщений VKMessageManager с авторизацией от группы (ссылка ниже)
VKMessageManager manager = new VKMessageManager();
manager.OnNewMessage += (message, sender) => {

    switch (message.Payload) // Получаем payload кнопок, после чего обрабатываем его
    {
        // payload кнопок приходит в данном формате, "hello" наша полезная нагрузка (payload)
        case "{\"button\":\"hello\"}": 
          
            await Api.Messages.SendAsync(new MessagesSendParams()
            {
                PeerId = message.PeerId.Value,                      // Отправим сообщение туда, откуда получили
                RandomId = random.Next(int.MinValue, int.MaxValue), // Уникальный идентификатор
                Message = "Кнопка \"Привет\" работает!!!"           // Сообщение
            });
                        
            break;
     }
};
manager.StartMessagesHandling();

```

Обработчик VKMessageManager [здесь](https://github.com/vknet/vk/discussions/1108).

Если у вас есть вопросы по данному методу, пишите их [сюда](https://github.com/vknet/vk/discussions/1106)

Для связи с [разработчиками](https://github.com/vknet/vk/wiki/Вопросы-разработчикам)

Подробную информацию о клавиатурах можно найти [здесь](https://vk.com/dev/bots_docs_3). 