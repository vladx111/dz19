# Домашнее задание к работе №19

## Задание 3. Вариант 11. Автомобиль

Записать в текстовый файл поля структуры «Автомобиль» из задания 3 работы №18. Для каждого поля использовать отдельную строку, чтобы сохранить пробелы в названии производителя.

## Алгоритм

1. Ввести марку, производителя, тип автомобиля, год выпуска и дату регистрации.
2. Проверить ввод и открыть файл `car.txt` в режиме `w`. При повторном запуске старая запись заменяется новой.
3. Записать поля структуры с помощью `fprintf` и закрыть файл.
4. Проверить результат записи и закрытия файла. Вывести сообщение об успехе или ошибке.

## Блок-схема

![Блок-схема алгоритма](avto19.png)

## Код программы

```c
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <locale.h>

struct Date
{
    int day, month, year;
};

struct Car
{
    char brand[50];
    char maker[100];
    char type[50];
    int year;
    struct Date reg;
};

int main(void)
{
    struct Car car;
    setlocale(LC_ALL, "");

    printf("Марка: ");
    if (scanf(" %49[^\n]", car.brand) != 1)
        return 1;

    printf("Производитель: ");
    if (scanf(" %99[^\n]", car.maker) != 1)
        return 1;

    printf("Тип: ");
    if (scanf(" %49[^\n]", car.type) != 1)
        return 1;

    printf("Год выпуска: ");
    if (scanf("%d", &car.year) != 1)
        return 1;

    printf("Дата регистрации (дд.мм.гггг): ");
    if (scanf("%d.%d.%d", &car.reg.day, &car.reg.month, &car.reg.year) != 3)
        return 1;

    FILE *f = fopen("car.txt", "w");

    if (f == NULL)
    {
        puts("Ошибка открытия файла.");
        return 1;
    }

    int result = fprintf(f, "%s\n%s\n%s\n%d\n%02d.%02d.%04d\n",
                         car.brand, car.maker, car.type, car.year,
                         car.reg.day, car.reg.month, car.reg.year);

    if (fclose(f) != 0 || result < 0)
    {
        puts("Ошибка записи.");
        return 1;
    }

    puts("Данные записаны в car.txt");
    return 0;
}
```

## Результат выполнения программы

```text
Марка: Ford
Производитель: Ford Motor Company
Тип: Седан
Год выпуска: 1998
Дата регистрации (дд.мм.гггг): 15.06.1999
Данные записаны в car.txt
```

Содержимое файла `car.txt`

```text
Ford
Ford Motor Company
Седан
1998
15.06.1999
```
