```Delphi
procedure DeleteLettersInPlayer(var player:TPlayer; word:string);
```

|Название|Тип|Назначение|
|---|----|---|
|player|[TPlayer](https://github.com/k0lan4ik/gameErudite/wiki/%D0%A2%D0%B8%D0%BF-TPlayer)|хранит информацию об игроке|
|word|string|введённое слово|

Удаляет каждую букву `word` из `player.letters`.

[![схема алгоритма](https://i.postimg.cc/rsKs385f/Delete-Letters-In-Player.jpg)](https://postimg.cc/zHYqRYth)