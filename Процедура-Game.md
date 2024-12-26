```Delphi
procedure Game(var players: TPlayers; var bank, SaveName: string; var dictionary:TWordDictionary;
  var currentplayer:integer);
```

|Название|Тип|Назначение|
|---|----|---|
|players|[TPlayers](https://github.com/k0lan4ik/gameErudite/wiki/%D0%A2%D0%B8%D0%BF-TPlayers)|хранит информацию об игроках|
|bank|string|банк букв|
|SaveName|string|название сохранения|
|dictionary|[TWordDictionary](https://github.com/k0lan4ik/gameErudite/wiki/%D0%A2%D0%B8%D0%BF-TWordDictionary)|словарь слов|
|currentPlayer|integer|текущий игрок|

Запускает игру начиная с `currentplayer`. Информация о игроках хранится в `players`. Банк букв хранится в `bank`. В `SaveName` записывается название сохранения. Словарь находится в `dictionary`.

[![схема алгоритма](https://i.postimg.cc/DZGZQ23s/Game.jpg)](https://postimg.cc/Fd9NNXRs)