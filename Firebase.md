# Настроить изменение данных в Firebase без авторизации.

Для изменения данных в Firebase без авторизации было добавлено правило:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write
    }
  }
}
```

# Записывать в базу пользователей, которые авторизовались в приложении (id).

До первой авторизации база пустая

![](https://github.com/LoC743/client-server-ios/blob/firebase/wiki/1.png)

После того как первый пользователь успешно авторизовался в приложение, в базе создается коллекция `users. \
В этой коллекции хранятся документы с идентификаторами пользователей ВКонтакте. \
В документах сохраняются поля профиля пользователя:
```
id : Int             // Идентификатор пользователя ВКонтакте
firstName : String   // Имя
lastName : String    // Фамилия
screenName : String  // Имя, которое используется вместо id
```

![](https://github.com/LoC743/client-server-ios/blob/firebase/wiki/2.png)

# Записывать каждому пользователю группы, которые он добавлял в приложении.

На экран, где отображается коллекция изображений группы, была добавлена кнопка, которая позволяет добавить группу в Firebase.

![](https://github.com/LoC743/client-server-ios/blob/firebase/wiki/3.png)

При нажатии на кнопку ее текст меняется на `Remove`.

![](https://github.com/LoC743/client-server-ios/blob/firebase/wiki/4.png)

И группа добавляется в коллекцию, которая создается для каждого пользователя `<id_пользователя>-groups`. Каждая добавленная группа хранится как документ, название(идентификатор) которого равен идентификатору группы.

![](https://github.com/LoC743/client-server-ios/blob/firebase/wiki/5.png)

Так же можно добавлять группы из поиска. Такие группы будут иметь в поле `isMember` значение `false`.

![](https://github.com/LoC743/client-server-ios/blob/firebase/wiki/6.png)

При нажатии на кнопку `Remove`, группа будет удалена из Firebase. Текст кнопки будет изменен на `Add`.

![](https://github.com/LoC743/client-server-ios/blob/firebase/wiki/7.png)

