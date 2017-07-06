# Работа с Vk-api

* API - Application Programming Interface - обычно, это набор какой-либо функциональности, представляемой чем-либо.

* VK API - набор http-методов, предоставляемых сервисом VK для получения какой-либо информации.

* Каждый запрос представляет собой GET-запрос на URL с префиксом https://api.vk.com/api.php?oauth=1&method=название_метода

* Ответ на каждый запрос представляет собой JSON-объект

## Реализация работы с API

### RestTemplate 

* Класс, предоставляющий возможность отправки HTTP-запросов на какой-либо сервер.

* RestTemplate умеет автоматически преобразовывать JSON-строки в Java-объекты с использованием HttpJson-конвертеров.

* Конвертеры - библиотека jackson-databind
* RestTemplate - библиотека spring-web

### Связанные понятия 

* @JsonProperty("first_name") private String firstName; - помогает конвертеру понять, что поле first_name в JSON нужно преобразовать в firstName в Java.

* UriComponentsBuilder - класс, позволяющий вставить параметры в запрос.

Проект Vk-Api представляет собой библиотеку (мы ее написали), для того, чтобы получать список друзей из контакта.

Проект имеет maven-структуру. Все зависимости берет maven на себя.

Чтобы получить библиотечный jar-файл, необходимо во вкладке Maven Projects сделать clean и package.

## JavaFX-приложение

Приложение состоит из трех компонентов:
* sample.fxml - файл, содержащий JavaFX разметку. Каждый компонент файла имеет id, помогающий на уровне кода обращаться к этим компонентам через аннотацию @FXML в контроллере.
* Controller - класс, принимающий на вход компоненты sample.fxml, а также содержащий основную логику работы программы.
* Main - класс, запускающий JavaFX приложение. Связывает sample.fxml с контроллером.

Приложение на JavaFX требует сторонних библиотек.
* vk-api
Подключение:
1. В проекте создать папку lib
2. В нее вставить jar-файл из папки с другим проектом.
3. File -> Project Structure -> Libraries -> + -> Java -> Выбираете jar из папки lib проекта 
* spring-web
1. File -> Project Structure -> Libraries -> + -> Maven -> spring-web -> org.springframework:spring-web:4.3.9.RELEASEspring-web -> OK -> OK ...
* jackson-databind
File -> Project Structure -> Libraries -> + -> Maven -> jackson-databind -> com.fasterxml.jackson.core:jackson-databind:2.9.0.pr4 -> OK -> OK ...

Настройка:
File -> Project Structure -> Artifacts -> + -> JAR -> From modules with dependencies -> OK -> OK ..






