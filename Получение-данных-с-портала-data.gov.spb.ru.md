# **Получение данных с портала data.gov.spb.ru**

Возможность скачивать данные с портала через API предоставляется только зарегистрированным пользователям. Регистрация очень простая и быстрая (фамилия, имя, отчество, дата рождения, email, пароль). После регистрации в личном кабинете можно посмотреть свой личный API-токен. Далее его нужно будет передавать в HTTP Header в формате “Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b”. 
Далее будет использоваться токен, который размещен на портале, как пример. В реальных запросах его следует заменить на Ваш личный токен, тогда все будет работать.

Все данные скачиваются в формате json. 

## **Скачивание данных через командную строку**

Запрос в командной строке -- самый быстрый способ получить данные с портала через API:

`curl http://data.gov.spb.ru/api/v1/datasets/78/versions/13/data/ -H 'Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b’`

Ссылка меняется в зависимости от того, какой набор данных нужно получить. 
Далее будет использоваться набор данных с id = 78 (Объекты недвижимого имущества и земельные участки).

## **Запросы к разным наборам данных**

### **Паспорт набора данных**

Запрос к ресурсу /datasets/{id}/ возвращает описание набора данных.

**Запрос**
`GET http://data.gov.spb.ru/api/v1/datasets/78/`

**Ответ**

    {
       "agency":"Комитет имущественных отношений Санкт-Петербурга",
       "description":"Перечень объектов недвижимого имущества, в т.ч. ЗУ, включенные в Реестр собственности СПб.",
       "responsible_fio":"Козак Людмила Александровна",
       "responsible_phone":"5764854",
       "responsible_email":"kozak@commim.spb.ru",
       "category":"Земля и имущество",
       "inf_system":"ИТС КУГИ Реестр",
       "periodicity":"Ежемесячно",
       "has_geodata":true,
       "tags":["реестр"],
       "data_set_url":"http://www.commim.spb.ru/objects/realty",
       "additional_description":""
    }

**Формат возвращаемого объекта**

    agency – Название организации поставщика
    responsible_fio – Фио ответственного
    responsible_phone — Телефон ответственного
    responsible_email – Email  ответственного
    category – Название категории набора данных
    periodicity – Переодичность обновления данных
    has_geodata – Флаг того, что набор данных содержит геоданные
    tags – Теги, которые содержит набор
    data_set_url - Ссылка на данные на сайте поставщика


### **Последняя актуальная версия набора данных**

Запрос к ресурсу /datasets/{id}/versions/latest/ возвращает описание последней версии данных.

**Запрос**
`GET http://data.gov.spb.ru/api/v1/datasets/78/versions/latest/`

    {
       "num_id":13,
       "create_at":"01.04.2016",
       "structure":
         [{
              "data_type":"Строка",
              "title":"region",
              "name":"Район",
              "description":"наименование района",
              "dimension":30,"is_primary":false
          },
          {
              "data_type":"Строка",
              "title":"obj_type",
              "name":"Тип объекта",
              "description":"тип объекта",
              "dimension":60,"is_primary":false
          },
          {
              "data_type":"Строка",
              "title":"address",
              "name":"Адрес",
              "description":"адрес объекта",
              "dimension":999,"is_primary":false
          },
          {
              "data_type":"Строка",
              "title":"obj_reestr_num",
              "name":"Реестровый номер",
              "description":"реестровый номер объекта",
              "dimension":30,"is_primary":false
          },
          {
              "data_type":"Строка",
              "title":"right",
              "name":"Правовой режим",
              "description":"правовой режим",
              "dimension":50,"is_primary":false
          },
          {
              "data_type":"Дробное число",
              "title":"obj_sqr",
              "name":"Площадь",
              "description":"площадь объекта",
              "dimension":null,
              "is_primary":false
          },
          {
              "data_type":"Строка",
              "title":"obj_kd_nmb",
              "name":"Кадастровый номер",
              "description":"кадастровый номер объекта",
              "dimension":25,"is_primary":false
          },
          {
              "data_type":"Текст",
              "title":"obj_dolya_spb",
              "name":"Доля Санкт-Петербурга в праве",
              "description":"доля СПб в праве на объект",
              "dimension":30,"is_primary":false
          },
          {
              "data_type":"Строка",
              "title":"obj_use",
              "name":"Использование",
              "description":"использование объекта",
              "dimension":200,"is_primary":false
          },
          {
              "data_type":"Дробное число",
              "title":"cost",
              "name":"Остаточная стоимость",
              "description":"остаточная стоимость",
              "dimension":null,"is_primary":false
          },
          {
              "data_type":"Дата",
              "title":"cost_date",
              "name":"На дату",
              "description":"Дата оценки",
              "dimension":null,"is_primary":false
          },
          {
              "data_type":"Дробное число",
              "title":"kad_cost",
              "name":"Кадастровая стоимость ЗУ",
              "description":"кадастровая стоимость ЗУ",
              "dimension":null,"is_primary":false
          },
          {
              "data_type":"Текст",
              "title":"right_doc",
              "name":"Основание регистрации права СПб",
              "description":"основание права СПб",
              "dimension":600,
              "is_primary":false
          },
          {
              "data_type":"Целое число",
              "title":"obj_id",
              "name":"Уникальный код",
              "description":"Уникальный код",
              "dimension":null,"is_primary":true
           }]
    }

**Формат возвращаемого объекта**

    "num_id" – id версии набора
    "create_at" – дата создания версии набора
    "structure" – Перечень атрибутов набора данных. Представлен в виде массива элементов вида:
    "data_type" – тип поля данных
    "title" -  имя атрибута
    "name" – русское имя атрибута
    "description" – описание атрибута
    "dimension" – размерность атрибута (null без размерности)
    "is_primary" – флаг, указывающий является ли атрибут ключом