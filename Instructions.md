# Планировщик задач

## Краткое описание
Task-Manager - это консольное приложение с уведомлениями, выполняющее различные функции: добавление, удаление, изменение задач, вывод уведомления по таймеру. Задача хранит id, имя, описание, дату и время, контакты и статус.

## Чтобы запустить этот проект необходимо:
1. Импортировать проект на свой PC
2. Распаковать архив с проектом в рабочую директорию
3. Открыть проект при помощи среды разработки(мною использована IntelliJ IDEA), выбрав корневую папку проекта

## Развертка БД
#### 1.Чтобы развернуть БД Вам необходимо скачать Docker Desktop по ссылке  
https://www.docker.com/products/docker-desktop  
#### 2. Запустите его  
#### 3. Перейдите в среду разработки, например, IntelliJ IDEA. В терминале нужно прописать команды:  

docker-compose up -d - это команда создаст контейнер с образом Mysql и запустит его.  

docker-compose ps - Вы можете убедится, что контейнер запущен. Данная команда позволить увидеть это.

docker exec -it <<id_container>> bash - подключение к контейнеру

mysql -u root -p - ввод пароля и логина, который указан в docker-compose.yml

CREATE DATABASE task; - создание БД в контейнере

exit

cat <<Абсолютный путь к файлу init.sql>> | docker exec -i <<id_container>> /usr/bin/mysql -u root --password='' task - инициализация таблиц в бд-task с помощью дампа и подключение к контейнеру

#### 4. Далее мы создаем нового пользователя user с паролем 1234, которому разрешены все действия в базе данных, а так же подключение с внешних клиентов.

CREATE USER 'user '@'localhost' IDENTIFIED BY '1234';  
GRANT ALL PRIVILEGES ON *.* TO 'user '@'localhost' WITH GRANT OPTION;  
CREATE USER 'user '@'%' IDENTIFIED BY '1234';  
GRANT ALL PRIVILEGES ON *.* TO 'user '@'%' WITH GRANT OPTION;  
FLUSH PRIVILEGES;  
exit  

#### 5. Далее подключаете БД в среде разработки БД, указывая 
Port = 3307  
User = user  
Password = 1234  
Database = task  

#### 6. Далее необходимо изменить файлы настроек hibernate.cfg.xml, database.properties
#### 7. Запустите