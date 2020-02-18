![image](https://lh3.googleusercontent.com/proxy/hu2J8Bas3zlyCqhEDExCRo2U5dtOJa0B9jvvWwmmnmpaLsvhrfe5u4_jaO4AZVDqeUwNIsMD3AbKH0kGKwf6N3bGfAMXr0qpLf3BxYEijFvQ0IL4LPqABzhBDw0)
![image](https://miro.medium.com/max/512/1*k73wp-nDid53eeQ0RDGvdw.png)	
![image](https://d1q6f0aelx0por.cloudfront.net/product-logos/0dd7193f-e747-4a15-b797-818b9fac3656-mysql.png)
### В данном проекте используются инструменты:
* Hibernate
* Spring MVC
* Spring data

Приложение запускается на сервере как SpringApplication, порт 8080.

# Model-View-Controller
## SpringMVC позволяет разделить программу на три модуля:
* Модель
* Представление
* Контроллер

После получения запроса от пользователя, контроллер будет решать какое выбрать представление в зависимости от того, какой ответ он получил от модели. Т.е. если пользователь захотел посмотреть всех Person т.е. обратился по адресу http://localhost:8080/person, контроллер выбрал соответствующий метод, в который передал модель, модель была заполнена в соответствии с запросом, и контроллер вывел её представление. 

![image](https://ps.w.org/wp-mvc/assets/icon-256x256.png?rev=1167836)

# Hibernate
Hibernate — самая популярная реализация спецификации JPA (Java Persistence API ), предназначенная для решения задач объектно-реляционного отображения.

Главная аннотация — @Entity (сущность), эта аннотация позволяет Java-объектам вашего класса быть связанными с БД. 

## Сущности

Сущность User будет основой для создания прочих	
```java
@MappedSuperclass
@AllArgsConstructor
@NoArgsConstructor
@Getter
@Setter
public class User {

      @GeneratedValue(strategy = GenerationType.TABLE) @Id private Integer id;
      private String fio;
      private String phone;

      public User(String fio, String phone) {
          this.fio = new String(fio);
          this.phone = new String(phone);
      }
}
```
Класс Person понадобится для составления таблиц в БД, он наследуется от User и также является сущностью.
```java
@Entity
@AllArgsConstructor
@NoArgsConstructor
@Getter
@Setter
public class Person extends User {
    private String login;
    private String password;
    private String mail;
    private List<Person> friend;
    private String status;
    private String dateOfLastVisit;

    public Person(Integer id, String fio, String phone, String login) {
        super(id, fio, phone);
        this.login = new String(login);
        this.password = "none";
        this.mail = "mail@mail.ru";
        // this.friend = null;
        this.status = "offline";
        this.dateOfLastVisit = "today";
    }
}
```


## Репозиторий
Для комфортной работы с базой данных есть интерфейс, в котором описаны основные функции работы с бд для сущности Person:
```java
public interface RepositoryPerson {
    public void addPerson(Person person);
    public void updatePerson(Person person);
    public void removePerson(int id);
    public Person getPersonById(int id);
    public List<Person> listPersons();
}
```
В классе RepositoryPersonImpl эти методы расписаны:
```java
@Repository
public class RepositoryPersonImpl implements RepositoryPerson {
    private static final Logger logger = LoggerFactory.getLogger(RepositoryPersonImpl.class);
   
    private SessionFactory sessionFactory;

    @Autowired(required = true)
    @Qualifier(value = "sessionFactory")
    public void setSessionFactory(SessionFactory sessionFactory) {
        this.sessionFactory = sessionFactory;
    }

    @Override
    public void addPerson(Person person) {
        Session sessionWrite = this.sessionFactory.openSession();
        sessionWrite.beginTransaction();

        sessionWrite.save(person);
        sessionWrite.getTransaction().commit();
        sessionWrite.close();

        logger.info("person successfully saved. person details: " + person);
    }
 ...
```
*Примечание: к каждой функции подключено логирование, чтобы можно было отслеживать все действия с бд.*

## Web-сервис
Работа с репозиторием будет идти через web-сервис, у которого есть только один параметр - репозиторий, с которым идёт работа. Это делается для того, чтобы избежать множественного подключения к бд.
	
Интерфейс сервиса:
```java
public interface PersonService {
    public void addPerson(Person person);
    public void updatePerson(Person person);
    public void removePerson(int id);
    public Person getPersonById(int id);
    public List<Person> listPersons();
}
```

Класс - сервис:
```java
@Service
public class PersonImpl implements PersonService {

    private RepositoryPerson repositoryPerson;

    @Autowired(required = true)
    @Qualifier(value = "repositoryPerson")
    public void setRepositoryPerson(RepositoryPerson repositoryPerson) {
        this.repositoryPerson = repositoryPerson;
    }

    @Override
    @Transactional
    public void addPerson(Person person) {
        this.repositoryPerson.addPerson(person);
    }
...
```
## MySql

Итоговая конфигурация проекта (файл application.yml):
```yml
server:
  port: 8080
spring:
  thymeleaf:
    prefix: file:src/main/resources/templates/
    cache: false
  jpa:
    hibernate:
      ddl-auto: create
  datasource:
    url: jdbc:mysql://localhost/noSkype
    username: root
    password:
```
