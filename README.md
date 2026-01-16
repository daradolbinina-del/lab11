# Домашнее задание к работе 11
## Условие задачи
С одномерным массивом, состоящим из n вводимых с клавиатуры
положительных и отрицательных целых чисел выполнить следующие
вычисления: cумму модулей элементов массива, расположенных после
последнего нулевого элемента.
## 1. Алгоритм и блок-схема
## Алгоритм
1. Начало программы
2. Ввод размера массива n
3. Выделение памяти для массива из n элементов
4. Ввод элементов массива с клавиатуры
5. Поиск индекса последнего нулевого элемента
6. Вычисление суммы модулей элементов после последнего нулевого элемента
7. Вывод результата
6. Конец программы
   
### Блок-схема
<img width="830" height="1337" alt="image" src="https://github.com/user-attachments/assets/c2b84f82-32a1-4326-9ca9-db4d77eb3fcf" />





## 2. Реализация программы

```
#define _CRT_SECURE_NO_WARNINGS
#define _USE_MATH_DEFINES
#include <locale.h>
#include <stdio.h>
#include <stdlib.h>
#include <conio.h>
#include <math.h>

int main() {
    setlocale(LC_ALL, "RUS");
    int n;

    printf("Введите размер массива: ");
    scanf("%d", &n);

  
    int* arr = (int*)malloc(n * sizeof(int));
    if (arr == NULL) {
        printf("Ошибка выделения памяти!\n");
        return 1;
    }

    printf("Введите %d целых чисел (положительных и отрицательных):\n", n);
    for (int i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }

    int lastZeroIndex = -1;
    for (int i = 0; i < n; i++) {
        if (arr[i] == 0) {
            lastZeroIndex = i;
        }
    }

    int sum = 0;

    if (lastZeroIndex != -1) {
       
        if (lastZeroIndex < n - 1) {
            printf("\nЭлементы после последнего нулевого элемента (индекс %d):\n", lastZeroIndex);

            for (int i = lastZeroIndex + 1; i < n; i++) {
                int absValue = abs(arr[i]);  
                sum += absValue;
                printf("arr[%d] = %d, модуль = %d\n", i, arr[i], absValue);
            }

            printf("\nСумма модулей элементов после последнего нулевого элемента: %d\n", sum);
        }
        else {
            printf("\nПоследний нулевой элемент находится в конце массива (индекс %d).\n", lastZeroIndex);
            printf("После него нет элементов для суммирования.\n");
        }
    }
    else {
        printf("\nВ массиве нет нулевых элементов.\n");
    }

    free(arr);

    return 0;
}

```


## 3. Результаты работы программы
<img width="687" height="230" alt="image" src="https://github.com/user-attachments/assets/6983a25d-6d97-4a7c-a1c2-99056c65aa96" />
