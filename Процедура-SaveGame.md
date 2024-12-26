```Delphi
procedure SaveGame(players: TPlayers; bank: string; currentPlayer: Integer;  SaveName: string);
```

|Название|Тип|Назначение|
|---|----|---|
|players|[TPlayers](https://github.com/k0lan4ik/gameErudite/wiki/%D0%A2%D0%B8%D0%BF-TPlayers)|хранит информацию об игроках|
|bank|string|банк букв|
|currentPlayer|integer|текущий игрок|
|SaveName|string|название сохранения|

Сохраняет игру. В файл заносится текущая информация о игроках из `players`. В `bank` хранится банк оставшихся букв. В `currentPlayer` номер текущего игрока. В `SaveName` название сохранения.

[![схема алгоритма](https://i.postimg.cc/cJhX8VBm/SaveGame.jpg)](https://postimg.cc/mccQvpqz)