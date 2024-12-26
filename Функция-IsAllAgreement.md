```Delphi
function IsAllAgreement(playersCount, currentplayer: Byte): Boolean;
```

|Название|Тип|Назначение|
|---|----|---|
|playersCount|Byte|количество игроков|
|currentPlayer|Byte|текущий игрок|

Опрашивает `playersCount` игроком, кроме `currentplayer` игрока, согласны ли они добавить слово в словарь. `currentplayer` автоматически считается согласным. Возвращает `true` если больше половины игроков согласны, в противном случае возвращает `false`.

[![схема алгоритма](https://i.postimg.cc/cHtkyK0g/Is-All-Agreement.jpg)](https://postimg.cc/ygBy08Js)