```Delphi
procedure FriendHelp(var players: TPlayers; currentPlayer: Byte);
```

|Название|Тип|Назначение|
|---|----|---|
|players|[TPlayers](https://github.com/k0lan4ik/gameErudite/wiki/%D0%A2%D0%B8%D0%BF-TPlayers)|хранит информацию об игроках|
|currentPlayer|integer|текущий игрок|

Осуществляет обмен двух выбранных символов. Первый выбран из `players[currentPlayer].letters`, второй из выбранного `players[].letters`.

[![схема алгоритма](https://i.postimg.cc/xTsDqvDN/Friend-Help.jpg)](https://postimg.cc/svZ0NZ23)