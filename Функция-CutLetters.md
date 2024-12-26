```Delphi
function CutLetters(var bank: string; count: TCountLetters): string;
```

|Название|Тип|Назначение|
|---|----|---|
|bank|string|банк букв|
|count|[TCountLetters](https://github.com/k0lan4ik/gameErudite/wiki/%D0%A2%D0%B8%D0%BF-TCountLetters)|количество удаляемых элементов|

Удаляет из `bank` первые `count` элементов и возвращает их.

[![схема алгоритма](https://i.postimg.cc/x12PM7vX/Cut-Letters.jpg)](https://postimg.cc/8jZWVZnG)