# Запросы
### `GET /users` 
Параметров на вход нет. Возвращает массив пользователей `users`

### `POST /user`
Параметры на вход:

* **id: string** 
Идентификатор пользователя

Возвращает объект пользователя `user`

### `POST /transactions`
Параметры на вход:

* **id: string** 
Идентификатор пользователя

Возвращает массив транзакций пользователя `transactions`


### `POST /stat/all-time`
Параметры на вход:

* **id: string** 
Идентификатор пользователя

Возвращает массив `categories` объектов `categoryQuantity`


### `POST /stat/period`
Параметры на вход:

* **id: string** 
Идентификатор пользователя
* **startDate: number** 
Дата начала периода в миллисекундах
* **endDate: number** 
Дата окончания периода в миллисекундах

Возвращает массив `categories` объектов `categoryQuantity`

### `POST import/:collectionId`
Параметры на вход:
* **collectionId: string** 
Идентификатор коллекции передаётся в URL. Возможные значения: users, accounts, transactions
* **body: text/csv**
Тело запроса принимает на вход csv файл с необходимыми данными.

**_Примеры файлов_**

**users.csv**

`name,age,sex`

`Андрей Воропаев, 20, male`

`Кирилл Жук, 21, female`


**accounts.csv**

`userId, money`

`L1NuOy93H9bl36Fh9sSy, 5000`

`L1NuOy93H9bl36Fh9sSy, 15000`


**transactions.csv**

`accountId,amount,category,created`

`2532,100,Категория,1574762941000`

`2532,150,Категория2,1572762941000`

### `POST /export`
Параметры на вход:
* **collection: string** 
Наименование коллекции (users или transactions)
* **id: string** 
Идентификатор пользователя. Используется при запросе транзакций. 

Возвращает массив запрашиваемых объектов. 

### `POST /categories`

Возвращает массив возможных категорий `categories`

# Объекты

### `categoryQuantity`
* **category: string** Название категории
* **quantity: number** Количество транзакций этой категории

