# pz8

![Alt text](URL to image "Optional title").
<img width="1792" height="921" alt="Снимок экрана 2026-03-19 115048" src="https://github.com/user-attachments/assets/9cd24672-af7c-4cc3-8c5a-e1afb5bf9674" />

Задание 1

     #include <iostream>

    using namespace std;

    int main() {
    // Настройка корректного отображения русского языка в консоли
    setlocale(LC_ALL, "Russian");

    int number; // Объявляем переменную для хранения числа
    cin >> number; // Считываем число с клавиатуры

    // Ваш код:
    if(number > 0) cout << "Положительное";


    return 0;
    }
Задание 2

     #include <iostream>

    using namespace std;
    int main() {
    int number; // Объявляем переменную для хранения числа
    cin >> number; // Считываем число с клавиатуры

    // Ваш код:
    if(number == 10) cout << "Число равно 10";
    if(number != 10) cout << "Число не равно 10";


    return 0; // Завершаем программу
    }

  Задание 3

     #include <iostream>

    using namespace std;
    int main() {
    int number;
    cin >> number;

    // Ваш код
    if(number < 0) cout << "Число отрицательное";
    else cout << "Число не отрицательное";



    return 0;
    } 

  Задание 4

    #include <iostream>

    using namespace std;

    int main() {
    int a, b; // Объявляем две переменные
    cin >> a >> b; // Считываем два числа сразу

    // Ваш код:
    if (a > b) cout << "Большее число: " << a;
    if (a < b) cout << "Большее число: " << b;
    if (a == b) cout << "Числа равны";

    return 0;
    }

  Задание 5

    #include <iostream>

    using namespace std;

    int main() {
    int number;
    cin >> number;

    // Ваш код:
     if(number >= 1 && number <= 10)
     cout << "Число принадлежит диапазону";
    else cout << "Число не принадлежит диапазону";


    return 0;
    } 

  Задание 6

     #include <iostream>

    using namespace std;

    int main() {
    int number;
    cin >> number;

    // Ваш код:
     if((number >= 1 && number <= 5) || (number >= 10 && number <= 15)) 
     cout << "Число принадлежит одному из диапазонов";
    else cout << "Число не принадлежит указанным диапазонам";


    return 0;
    }

  Задание 7

    #include <iostream>

    using namespace std;

    int main() {
    int number;
    cin >> number;

    if (number > 0 && number % 2 == 0 && number < 100) {
        cout << "Подходит" << endl;
    } else {
        cout << "Не подходит" << endl;
    }

    return 0;
    }
