```Delphi
procedure ReadSave(var players: TPlayers; var bank:string; var currentPlayer: Integer; SaveName: string);
```

|Название|Тип|Назначение|
|---|----|---|
|players|[TPlayers](https://github.com/k0lan4ik/gameErudite/wiki/%D0%A2%D0%B8%D0%BF-TPlayers)|хранит информацию об игроках|
|bank|string|банк букв|
|currentPlayer|integer|текущий игрок|
|SaveName|string|название сохранения|

Загружает сохранение. В `SaveName` хранится название загружаемого сохранения. Информация о игроках заносится в `players`. В `bank` хранится банк оставшихся букв. В `currentPlayer` записывается номер игрока который будет ходить следующим.

[![схема алгоритма](https://i.postimg.cc/xCyYHjFZ/ReadSave.jpg)](https://postimg.cc/9RMvH22P)