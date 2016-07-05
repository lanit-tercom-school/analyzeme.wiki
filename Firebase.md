### Firebase.com

#### Spark plan
(бесплатный)
 
База данных:
 1. До 100 одновременных подключений
 2. 1 Гб хранимых данных

NoSQL, данные записываются и хранятся в JSON и получаются по API: доступны как с клиента, так и с сервера.

Хранилище файлов:
 1. До 50000 обращений к файлу
 2. 5 Гб хранимых данных

Можно также использовать бесплатную Firebase Authentication, интегрированную с этими хранилищами.
 
#### Организация работы

Пример кода взаимодействия с firebase auth на java:
```java
FirebaseAuth auth = FirebaseAuth.getInstance();
auth.signInWithEmailAndPassword(email, password)
    .addOnCompleteListener(new OnCompleteListener() {
        @Override
        public void onComplete(Task task) {
            if (task.isSuccessful()) {
                FirebaseUser user = task.getResult().getUser();
                String email = user.getEmail();
                // ...
            }
        }
    });
```

Для работы с базой можно формировать запросы к REST API вручную:
 * [example (c#)](http://blog.diniscruz.com/2014/03/c-example-of-using-firebase-rest-api.html)
 * [package for java](https://firebase.google.com/docs/reference/serverreference/com/google/firebase/database/package-summary)

Для использования в javascript

![2016-07-04_13-34-23](https://cloud.githubusercontent.com/assets/8055513/16558076/137e84b0-41ec-11e6-8024-38e629206ba3.png)

Затем используется похожее:
![2016-07-04_13-36-36](https://cloud.githubusercontent.com/assets/8055513/16558154/62a5b572-41ec-11e6-8475-e280c59d12c3.png)


#### Ссылки
 * [firebase](https://www.firebase.com/)
 * [web-example](https://codelabs.developers.google.com/codelabs/firebase-web/#0)
 * [source-code example](https://github.com/firebase/friendlychat)
