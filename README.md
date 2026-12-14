# java-webapp

Підсумковий проєкт курсу «Програмування з використанням технології Java»: бекенд інтернет-магазину
з REST API, JSP-вітриною та адмін-панеллю.

**Фронтенд** (React + TypeScript + Vite) винесено в окремий репозиторій:
https://github.com/Cennge/commerce-frontend

## Стек

| Шар | Технології |
|---|---|
| Сервер | Jakarta Servlet 6, Apache Tomcat 11, Java 17+ (збірка на 21) |
| IoC | Google Guice 7 + `guice-servlet` (маршрути та фільтри в `IocServletsModule`) |
| Дані | MySQL 8.4, чистий JDBC (шар `DataContext` + DAO) |
| JSON | Gson (серіалізація полів, не геттерів) |
| Автентифікація | `Authorization: Basic` → токен JWT (HS256), далі `Authorization: Bearer` або `?ua=` |
| Файли | multipart (`commons-fileupload2`), сховище на диску |
| Тести / API | JUnit 5, колекція Postman + Newman |

## Можливості

- Каталог: розділи з підрозділами, товари з версіями (кольори/модифікації), пошук за slug.
- Кошик користувача: додавання, зміна кількості, видалення, оформлення, історія замовлень,
  перехід `GET /cart?buy` (початок оформлення).
- Реєстрація, вхід, ролі, перелік доступу з пагінацією.
- Адмін-панель: розділи, товари, версії, завантаження зображень.
- Єдиний формат відповіді REST: `RestResponse { status, meta, data }`
  (посилання, параметри та пагінація в `meta`).
- CORS-фільтр, фільтр кодування, фільтр автентифікації.

## REST API

| Метод і шлях | Призначення |
|---|---|
| `POST /user` | реєстрація |
| `GET /user` | вхід (`Authorization: Basic base64(login:password)`) → токен |
| `GET /user/me`, `/user/available`, `/user/access` | перевірка токена, доступність логіна, перелік доступу |
| `GET /section`, `/section/{slug}` | розділи; розділ з підрозділами та товарами з версіями |
| `GET /product`, `/product/{id або slug}` | товари; товар з версіями |
| `GET /cart` | відкритий кошик користувача (`data: null`, якщо його немає) |
| `GET /cart?buy` | кошик з початком оформлення: `meta.parameters.checkoutStarted / checkoutReady`, `meta.links.confirm` |
| `POST /cart?pvid=…` | додати товар (id версії або id товару без версій) |
| `PATCH /cart?ciid=…&delta=+1\|-1` | змінити кількість (або `&cnt=N`) |
| `DELETE /cart?ciid=…` / `DELETE /cart` | видалити позицію / скасувати кошик |
| `POST /cart/checkout` | оформити замовлення |
| `GET /cart/history`, `/cart/ordered`, `/cart/dropped` | закриті кошики |
| `GET /storage/{file}` | зображення зі сховища |

Помилки віддаються в тому самому форматі: `status.isOk = false`, `status.code`, пояснення в `data`.

## Сторінки (JSP)

`/` головна, `/catalog`, `/catalog/{slug}` вітрина, `/product/{slug}`, `/signup`, `/admin/*` адмін-панель,
`/about`, `/privacy`.

## Структура

```
src/main/java/step/learning/java231web/
  ioc/        Guice: маршрути, фільтри, сервіси
  servlets/   REST-сервлети та сторінки
  rest/       RestResponse, RestMeta, RestPagination, RestServlet
  data/       DataContext, DAO (users, sections, products, versions, cart), DTO
  services/   db, hash, kdf, token (JWT), storage, form, time
  filters/    Auth, Cors, Encoding, Logger
src/main/webapp/   JSP-сторінки, CSS
postman/           колекція Postman та результат прогону Newman
screenshots/       скриншоти виконаних завдань
```

## Запуск

1. **MySQL 8.4** (наприклад, у Docker):
   ```
   docker run -d --name mysql-java231 -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root mysql:8.4
   ```
   Створіть базу `java_231` і користувача `user_231j` / `pass_231` з правами на неї
   (рядок підключення — `services/db/MySqlDbService.java`). Таблиці та початковий каталог
   створюються застосунком самостійно при першому запуску.
2. **Збірка**:
   ```
   mvn -B package
   ```
3. **Tomcat 11**: скопіюйте `target/java-webapp.war` до `webapps/` і запустіть.
   Застосунок: http://localhost:8080/java-webapp/
4. Каталог зображень: `~/java-webapp/storage` (змінюється `-Djava-webapp.storage=…`).

## Перевірка API

Колекція `postman/cart.postman_collection.json` (кошик, помилки 401/403/404/409/422, `?buy`):

```
newman run postman/cart.postman_collection.json
```

Останній прогін: 102 запити, 198 перевірок, 0 помилок (`postman/cart-run.txt`).
