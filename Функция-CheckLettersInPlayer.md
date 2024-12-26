```Delphi
function CheckLettersInPlayer(var word: String; letters: string): Boolean;
```

|Название|Тип|Назначение|
|---|----|---|
|players|[TPlayers](https://github.com/k0lan4ik/gameErudite/wiki/%D0%A2%D0%B8%D0%BF-TPlayers)|хранит информацию об игроках|
|bank|string|банк букв|
|SaveName|string|название сохранения|
|dictionary|[TWordDictionary](https://github.com/k0lan4ik/gameErudite/wiki/%D0%A2%D0%B8%D0%BF-TWordDictionary)|словарь слов|
|currentPlayer|integer|текущий игрок|

|Тип возвращаемого значения| Назначение |
|---|---|
|Boolean|есть ли буквы из слова у игрока|

Принимает строку word и строку letters. Проверяет можно ли составить word из букв строки letters. Возвращает true если можно, false если нет.

[![схема алгоритма](https://i.postimg.cc/NMh0SSBh/Check-Letters-In-Player.jpg)](https://postimg.cc/CZNYfvRJ)