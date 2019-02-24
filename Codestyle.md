h1. Code-style

Code-style is established to unify core creation, simplify support and navigation.
Code-style is mandatory in all cases, except for the situation when is directly reduces readability and the ability to understand code.

h2. Tabulation

In С/С++ files indentation of 4 whitespaces should be used in most cases. It is allowed to indent and beautify code, tables, lists with additional spaces if it improves readability.
Tabulations (\t) are prohibited in all source code files, except for the ones that need it (i.e. Makefile)

Причина для такого решения - автор в отступах иногда передает часть семантики кода, и необходимо сохранять ее вне зависимости от размера отступа у читающего код.

h2. Line endings

CoreCvs uses UNIX line endings ("\n").

h2. File nameing

С/С++ files are named with camelCase, with lowercase first letter. Причина этого в удобстве использования авто дополнения в командной строке.
Если файл начинается с аббревиатуры - то все ее буквы приводятся к нижнему регистру.

Example:
* rgbBuffer.cpp
* graphPlotDialog.cpp

h2. Именование классов и иx элементов

Классы именуются с заглавной буквы, используя CamelCase
Поля - с строчной буквы "m", используя CamelCase (исключением являются общепринятые поля типа x,y в объекте типа "Точка")
        Обратите внимание на то, что следует избегать публичных полей в крупных объектах
    Функции - с маленькой буквы, используя CamelCase. Исключение здесь - статические функции возвращающие экземпляр объекта, поскольку они семантически близки к конструкторам.
    Переменные - всегда сo строчной, как параметры, так и локальные переменные. Единственное исключение имена переменных в математических алгоритмах в тех случаях, когда математическая традиция требует использовать большие буквы - например названия матриц.


h2. Особенности синтаксиса.

После конструкций if, for, while всегда ставятся скобки, даже тогда когда за ними идет одна строчка. Из этого правила возможны исключения, когда с помощью if-return делается выбор выриантов

Между if for while switch и круглой скобкой ставится пробел. Так же пробелы ставлятся после ; внутри for. Пробелами окружаются унарные и тренарный операторы.

for (int i = 0; i < 10; i++) {
    printf("Num=%d\n", i);
}

Следует избегать делать строки длинее 120 символов. Это почти всегда возможно и оправдано.

h2. Git usage
    Приватные ветки которые можно отводить свободно в неограниченом количестве можно класть свои промежуточные коммиты
