```Delphi
procedure PlayerStep(var players: TPlayers; var bank: string; var dictionary: TWordDictionary;
  currentPlayer, prevPlayer: Byte);
```

|Название|Тип|Назначение|
|---|----|---|
|players|[TPlayers](https://github.com/k0lan4ik/gameErudite/wiki/%D0%A2%D0%B8%D0%BF-TPlayers)|хранит информацию об игроках|
|bank|string|банк букв|
|dictionary|[TWordDictionary](https://github.com/k0lan4ik/gameErudite/wiki/%D0%A2%D0%B8%D0%BF-TWordDictionary)|словарь слов|
|currentPlayer|Byte|текущий игрок|
|prevPlayer|Byte|текущий игрок|

Проводит один игровой ход. В `players` хранится информация о игроках. В `bank` банк оставшихся букв. В `dictionary` словарь допустимых слов. В `currentPlayer` номер игрока, совершающего ход. В `prevPlayer` номер предыдущего игрока.

[![схема алгоритма](https://i.postimg.cc/kgd2WLBk/Player-Step.jpg)](https://postimg.cc/WhXpvWmn)