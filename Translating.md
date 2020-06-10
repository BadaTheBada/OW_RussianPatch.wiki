# Переводчикам

## Начало работы
Чтобы присоединиться к команде переводчиков, вам необходимо зарегистрироваться в GitHub, а также изучить общую [информацию о локализации](https://oldworldaddicts.proboards.com/thread/35/translation-template), правила работы со специальным синтаксисом и гайд по переводу игры.

Файлы, которым требуется перевод, находятся [здесь](https://github.com/BadaTheBada/OW_RussianPatch/tree/master/Russian). Их оригиналы вы всегда можете найти на своем компьютере: C:\Program Files\Epic Games\OldWorldTestBranch\Reference\XML или 
C:\Program Files\Epic Games\OldWorld\Reference\XML.

Выберите файл и внесите правки, затем предложите нам новую версию (_Propoose file change_ -> _Create pull request_), заполнив поля с описанием. Всю работу можно выполнять прямо на сайте или в любом удобном редакторе.

## Легкая работа
Есть файлы, перевод которых не требует больших временных затрат и подойдет новичкам:
1. [text-hint](https://github.com/BadaTheBada/OW_RussianPatch/blob/master/Russian/text-hint-change.xml) - советы на экране загрузки;
2. [text-miscOptions](https://github.com/BadaTheBada/OW_RussianPatch/blob/master/Russian/text-miscOptions-change.xml)
3. [text-mission](https://github.com/BadaTheBada/OW_RussianPatch/blob/master/Russian/text-mission-change.xml)
4. [text-project-event](https://github.com/BadaTheBada/OW_RussianPatch/blob/master/Russian/text-project-event-change.xml)
5. [text-trait](https://github.com/BadaTheBada/OW_RussianPatch/blob/master/Russian/text-trait-change.xml) 

## Процесс перевода
Во избежание рассогласования перевода предлагаю:
* Соблюдать следующий порядок при переводе существительных нескольких форм:
1. Падежи (именительный, родительный, дательный, винительный, творительный, предложный) + ед.ч.
2. Падежи + мн.ч.

При переводе прилагательных:
1. Падежи + ед.ч. + м.р.
2. Падежи + ед.ч. + ср.р.
3. Падежи + ед.ч. + ж.р.
4. Падежи + мн.ч.


* Соблюдать стилистическое единство:
    * В интерфейсе обращаться к игроку на "вы";
    * Не использовать букву "ё";
    * В сегментах-предложениях писать с заглавной буквы только: начало предложения, первое слово из имен собственных (Silicon Valley -> Кремниевая долина)


* Поддерживать систему комментариев:
    * Отмечать непереведенные строки комментарием "Требуется перевод";
    * Использовать комментарий "Требуется уточнение" для строк, перевод которых вызывает сомнения, сложности;
    * Оставлять переводческие комментарии, если вы столкнулись с трудностями и нашли пути решения.