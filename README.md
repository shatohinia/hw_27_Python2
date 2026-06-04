   # Домашнее задание №27
## 1. Подготовка и выполнение через вертуальное окружение

 - sudo apt install python3-venv
 - python3 -m venv venv
 - source venv/bin/activate
 - pip install Jinja2
 - deactivate (для выхода из окружения)
## 2. Выполнение задания весь код в одном файле

 - import os
 - from jinja2 import Template
 - print("=== ЗАДАНИЕ 1: ФУНКЦИИ ===")
### 2.1 Создаем функцию
 - def multiply_numbers(a, b):
    - return a * b
### 2.2 Вызываем её и выводим результат
 - result = multiply_numbers(5, 7)
 - print(f"Результат умножения 5 на 7 равен: {result}")
 - print("\n=== ЗАДАНИЕ 2: РАБОТА С ФАЙЛАМИ ===")
 - file_name = "test.txt"
 - text = "Это тестовый файл для домашнего задания по программированию"
### 2.2 Открываем файл на запись ('w' - write) и записываем текст
 - with open(file_name, "w", encoding="utf-8") as file:
    -  file.write(text)
### 2.3 Открываем тот же файл на чтение ('r' - read)
 - with open(file_name, "r", encoding="utf-8") as file:
    -  content = file.read()    
 - print("Содержимое прочитанного файла:")
 - print(content)
 - print("\n=== ЗАДАНИЕ 3: ДИРЕКТОРИИ И ПУСТЫЕ ФАЙЛЫ ===")
 - dir_name = "myDir"
### 2.4 Проверяем, существует ли папка. Если нет - создаем
 - if not os.path.exists(dir_name):
    -  os.mkdir(dir_name)
### 2.5 Переходим внутрь этой директории
 - os.chdir(dir_name)
### 2.6 Создаем три пустых файла
 - file_list = ["file1.txt", "file2.txt", "file3.txt"]
 - for f_name in file_list:
 #### 2.6.1 Открываем на запись и сразу закрываем - получается пустой файл
 - with open(f_name, "w"): 
 - pass 

### 2.7 Выводим список файлов в текущей директории
 - print("Список файлов в директории myDir:")
 - print(os.listdir('.'))

### 2.8 ВАЖНО: Возвращаемся на уровень назад, чтобы Задание 4 создалось в корне проекта
 - os.chdir("..")
 - print("\n=== ЗАДАНИЕ 4: ШАБЛОНИЗАТОР JINJA ===")
#### 2.9. Создаем HTML-шаблон (используем цикл for из синтаксиса Jinja)
    - html_template = """
    - <!DOCTYPE html>
     - <html>
 - <head><title>Список пользователей</title></head>
 - <body>
    -  <h2>Наши пользователи:</h2>
    - <ul>
    -  {% for user in users %}
    -   <li>Имя: {{ user.name }} | Email: {{ user.email }}</li>
    - {% endfor %}
    -  </ul>
 - </body>
 - </html>
 - """
### 2.10 Сохраняем шаблон в файл (как в задании)
 - with open("template.html", "w", encoding="utf-8") as file:
    -  file.write(html_template)
### 2.11 Создаем список словарей с пользователями
 - users_data = [
    -  {"name": "Игорь", "email": "igor@dev.com"},
    - {"name": "Анна", "email": "anna@test.ru"},
    -  {"name": "Джон", "email": "john@cyberpunk.net"}
 - ]
### 2.12 Читаем шаблон, передаем в него данные и рендерим!
 - with open("template.html", "r", encoding="utf-8") as file:
    -  template_content = file.read()
### 2.13 Инициализируем Jinja и вставляем наш список в переменную 'users' внутри HTML
 - jinja_template = Template(template_content)
 - final_html = jinja_template.render(users=users_data)
 - print("Готовый HTML-код после обработки Jinja:")
 - print(final_html)
