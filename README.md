# 📌 bash

Иногда нам приходится работать с удаленными серверами, у которых нет графического интерфейса. В этом случае полезно иметь возможность использовать команды bash. Они позволяют нам выполнять обычные действия, такие как создание, редактирование, удаление файлов и папок через интерфейс командной строки. 

Я рад поделиться некоторыми командами bash, которые я использовал для выполнения задач во время моих исследований по обеспечению качества.

## Task 1

##### Работа с файлами и каталогами
```bash
~                                     # Домашняя директория
pwd                                   # Показать текущий путь к каталогу
mkdir test1                           # Создание директории с именем test1
cd test1                              # Переход в нужный каталог
touch file{1,2,3}.txt.                # Создание файла 1.2.3.txt в директории test1
ls                                    # Проверка содержимого в директории test1
cd                                    # Переход в домашнюю директорию
mkdir test2                           # Создание директории test2 в домашней директории
rmdir test2                           # Удаление директории test2 
cd mv ~/test1                         # Вернуться в директорию test1
rm file2.txt                          # Удаление файла 2 
mkdir test3                           # Созданеие директории test3
touch file{4,5}.txt                   # Добавление файлов 4,5 в директорию test3
cd ..                                 # Возвращение в родительскую директорию
rmdir -rf test3                       # Удаление директории test3  
ls                                    # Убеждаемся, что каталог test3 был удален
mkdir test4                           # Создание директории test4
mv ~/test1/file{1,3}.txt ~/test4      # Перемещаем file1.txt и file3.txt из директории test1 в директорию test4
echo line11 >> file1.txt              # Добавляем 3 строки в file1.txt
echo line12 >> file1.txt            
echo line13 >> file1.txt
cat file1.txt                         # Проверяем содержимое file1.txt
echo line31 >> file3.txt              # Добавляем 3 строки в file3.txt
echo line32 >> file3.txt
echo line33 >> file3.txt
cat file1.txt file3.txt               # Проверяем содержимое в file1.txt и file3.txt вместе
nano file1.txt + manual replacement   # Используя один из редакторов, изменяем все строки в file1.txt и file3.txt
nano file3.txt + manual replacement 
```
## Task 2
##### Редактирование файлов, проверка и отключение процессов, пингование веб-сайтов
```bash
mkdir test3                                   # Создание директории test3 
cd test3                                      # Открытие директории test3 
echo -e "row1\nrow2\nrow3\nrow4" > file4.txt  # Добавление 3 файлов в test3, каждая из которых должна содержать по 4 строки
echo -e "row1\nrow2\nrow3\nrow4" > file5.txt  
echo -e "row1\nrow2\nrow3\nrow4" > file6.txt 
grep "row2" file5.txt                         # Находим строку "row2" в file5.txt 
grep -R "row" .                               # Находим строку "row" в директории test3 
grep -c "row" file6.txt                       # Подсчитывем количество строк, содержащих слово "row" в file6.txt
find . -name "file5.txt"                      # Находим file5.txt в директории test3 
find . -name "file5.txt" -delete              # Ищем file5.txt и удаляем его
echo test > file4.txt                         # Используем команду echo, добавляем слово "test" в file4.txt
sed 's/test/fail/g' file4.txt                 # Меняем слово "test" в file4.txt на слово "fail"
echo test >> file4.txt                        # Добавляем слово "test" в file4.txt, чтобы сохранить содержимое
ps aux                                        # Просмотр всех процессов в системе
kill 666                                      # Убиваем процесс 666 в консоли
ping artsiomrusau.com                         # Проверяем доступность веб-сайта artsiomrusau.com используя ping
ping -c 5 artsiomrusau.com                    # Отправить 5 пакетов по адресу artsiomrusau.com  
curl https://petstore.swagger.io/v2/pet/      # Используя GET и команду curl, получаем информацию о зарегистрированных питомцах с любым статусом на https://petstore.swagger.io
findByStatus?status=registered                
curl -X POST https://petstore.swagger.io/     # Используя POST и команду curl, создём нового пользователя на https://petstore.swagger.io
--data "username=Darrel_Volkman80" 
--data "firstName=Darrel" 
--data "lastName=Volkman" 
--data "email=Darrel_Volkman80@gmail.com" 
--data "password=g8kq2W1z_utLEBs" 
--data "phone=7442783865" 
--data "userStatus=0"
```
