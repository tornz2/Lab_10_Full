# Лабораторная работа №10
---

## 1. Вариант

**Вариант 5**

---

## 2. Условие задачи

![Условие задачи](sourse/lab10_.png)

---

## 3. Блок-схема

* **Блок-схема Main:**
  <p align="center">
  <img src="sourse/10_main.svg" alt="Main:" width="400">
</p>

* **Блок-схема def_1:**
  <p align="center">
  <img src="sourse/10_area_tringle.svg" alt="area_tringle:" width="400">
</p>
  
* **Блок-схема def_2:**
 <p align="center">
  <img src="sourse/10_opr.svg" alt="opr:" width="400">
</p>
  
* **Блок-схема def_3:**
 <p align="center">
  <img src="sourse/Lab9_def3.drawio.svg" alt="def_3:" width="400">
</p>
  
* **Блок-схема def_4:**
 <p align="center">
  <img src="sourse/Lab9_def4.drawio.svg" alt="def_4:" width="400">
</p>

---

## 4. Реализация программы

```c
#include <locale.h>
#include <stdio.h>
#include <math.h>


float area_triangle(float size);
void draw_triangle(int size, char part);
int opr(int size);


int main(){
    setlocale(LC_ALL, ".UTF8");

    int size, choice;
    char part;

    printf("Размер фигуры:\n");
    scanf("%d", &size);

    printf("Чем рисовать:\n");
    scanf(" %c", &part);

    do {
        printf("\nЧто делаем?\n");
        printf("1) Рассчитать площадь\n");
        printf("2) Вывести определение фигуры\n");
        printf("3) Нарисовать фигуру\n");
        printf("4) Выход\n");

        scanf("%d", &choice);

        switch (choice) {
            case 1:
                printf("\nПлощадь: %.10f\n", area_triangle((float)size));
                break;
            case 2:
                opr(size);
                break;
            case 3:
                draw_triangle(size, part);
                break;
            case 4:
                break;
            default:
                printf("От 1 до 4.\n");
        }
    } while (choice != 4);


    return 0;
}


float area_triangle(float size) {
    float c = (size * size) / 2.0f;
    return c;
}


int opr(int size){
    printf("a = b = %d, c = %.5f. Угол ACB = 90.", size, sqrt(2 * (size * size)));


    return 0;
}


void draw_triangle(int size, char part) {
    //Скат влево (Only контур)
    for (int i = 0; i <= size; i++) {
        for (int j = size; j > i; j--){
            printf("  ");
        }
        for (int g = 1; g <= i; g++) {
            if (g == 1 || g == i || i == size){
                printf("%c ", part);
            } else printf("  ");
        }
        printf("\n");
    }   
    printf("\n\n");
}
```

---

## 5. Результат работы программы

**Входные данные (контрольный пример):**
```text
part = "@"
size = 5
1
2
3
4
```

**Консольный вывод:**

```text
Размер фигуры:
5
Чем рисовать:
@

Что делаем?
1) Рассчитать площадь
2) Вывести определение фигуры
3) Нарисовать фигуру
4) Выход
1

Площадь: 12,5000000000

Что делаем?
1) Рассчитать площадь
2) Вывести определение фигуры
3) Нарисовать фигуру
4) Выход
2
a = b = 5, c = 7,07107. Угол ACB = 90.
Что делаем?
1) Рассчитать площадь
2) Вывести определение фигуры
3) Нарисовать фигуру
4) Выход
3
          
        @ 
      @ @ 
    @   @ 
  @     @ 
@ @ @ @ @ 



Что делаем?
1) Рассчитать площадь
2) Вывести определение фигуры
3) Нарисовать фигуру
4) Выход
4
```

---

## 6. Информация о разработчике

*Бурыкин Александр бТИИ-262*
