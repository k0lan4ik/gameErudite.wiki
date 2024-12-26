```Delphi
function CheckWordInDictionary(word: string; var dictionary: TWordDictionary; var index: Integer): Boolean;
```

|Название|Тип|Назначение|
|---|----|---|
|word|string|слово для добавления|
|dictionary|[TWordDictionary](https://github.com/k0lan4ik/gameErudite/wiki/%D0%A2%D0%B8%D0%BF-TWordDictionary)|словарь слов|
|index|Integer|место где находится (куда вставить) слово|

Ищет `word` в `dictionary`. Возвращает `true` если `word` был найден, в противном случае `false`. В `index` записывается позиция `word` в `dictionary`, если он есть. Если же `word` нет, в `index` записывается позиция первого слова, которое больше `word`.

[![схема алгоритма](https://i.postimg.cc/9M5qjrCQ/Check-Word-In-Dictionary.jpg)](https://postimg.cc/jWcjHqDp)