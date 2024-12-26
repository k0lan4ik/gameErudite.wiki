```Delphi
procedure AddToDictionary(var dictionary: TWordDictionary; word: string; index: index);
```

|Название|Тип|Назначение|
|---|----|---|
|dictionary|TWordDictionary|словарь слов|
|word|string|слово для добавления|
|index|index|индекс позиции для вставки слова|

Принимает dictionary типа [TWordDictionary](https://github.com/k0lan4ik/gameErudite/wiki/%D0%A2%D0%B8%D0%BF-TWordDictionary), строку word, целое число index.
Добавляет word в dictionary на index позицию.


[![Схема алгоритма](https://i.postimg.cc/3NmmzmP1/Add-To-Dictionary.jpg)](https://postimg.cc/H8WrycW8)