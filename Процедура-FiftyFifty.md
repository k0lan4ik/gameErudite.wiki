```Delphi
procedure FiftyFifty(var player: TPlayer; var bank: string);
```

|Название|Тип|Назначение|
|---|----|---|
|player|[TPlayer](https://github.com/k0lan4ik/gameErudite/wiki/%D0%A2%D0%B8%D0%BF-TPlayer)|хранит информацию об игроке|
|bank|string|банк букв|

Заменяет 5 выбранных букв из `player.letters` на 5 первых букв из `bank`.

[![схема алгоритма](https://i.postimg.cc/fyWmRzGn/Fifty-Fifty.jpg)](https://postimg.cc/DJD8CTfB)