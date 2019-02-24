# Code-style

Code-style is established to unify core creation, simplify support and navigation.
Code-style is mandatory in all cases, except for the situation when is directly reduces readability and the ability to understand code.

## Tabulation

In С/С++ files indentation of 4 whitespaces should be used in most cases. It is allowed to indent and beautify code, tables, lists with additional spaces if it improves readability.
Tabulations (\t) are prohibited in all source code files, except for the ones that need it (i.e. Makefile)

Reason for this is that the author of the code could use indentation as a way to emphasize the semantics of the code, and this need to be preserved regardless of the code reader IDE setup. 

## Line endings

CoreCVS uses UNIX line endings ("\n").

## File nameing

С/С++ files are named with camelCase, with lowercase first letter. The reason for this is to more effectively use autocomplete in the command line.
  If filename starts with abbreviation all abbreviation letters are used in lower case.

Example:
* rgbBuffer.cpp
* graphPlotDialog.cpp

## Naming of the Classes and methods

Классы именуются с заглавной буквы, используя CamelCase
Поля - с строчной буквы "m", используя CamelCase (исключением являются общепринятые поля типа x,y в объекте типа "Точка")
        Обратите внимание на то, что следует избегать публичных полей в крупных объектах
    Функции - с маленькой буквы, используя CamelCase. Исключение здесь - статические функции возвращающие экземпляр объекта, поскольку они семантически близки к конструкторам.
    Переменные - всегда сo строчной, как параметры, так и локальные переменные. Единственное исключение имена переменных в математических алгоритмах в тех случаях, когда математическая традиция требует использовать большие буквы - например названия матриц.


## Особенности синтаксиса.

После конструкций if, for, while всегда ставятся скобки, даже тогда когда за ними идет одна строчка. Из этого правила возможны исключения, когда с помощью if-return делается выбор выриантов

There should be a white-space between **if** **for** **while** **switch** and the opening bracket. Так же пробелы ставлятся после ; внутри for. Пробелами окружаются унарные и тренарный операторы.


> for (int i = 0; i < 10; i++) {
>     printf("Num=%d\n", i);
> }

Следует избегать делать строки длинее 120 символов. Это почти всегда возможно и оправдано.

## Git usage

Приватные ветки которые можно отводить свободно в неограниченом количестве можно класть свои промежуточные коммиты
