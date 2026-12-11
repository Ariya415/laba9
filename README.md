# Лабораторная работа 9 — HTTP API на Spring Boot
10 академических часов. JDK 25, IntelliJ IDEA, Maven, Spring Boot 3.5.7, Spring MVC, Jakarta Validation, JdbcTemplate, H2.

## Что уже подготовлено
Lab09Application — единственный класс с main, запускает HTTP-сервер.
Product — внутренняя модель; ProductResponse — DTO ответа; StockRequest — DTO изменения остатка.
ProductRepository и JdbcProductRepository — готовые контракт и SQL. Connection создаёт DataSource,
JdbcTemplate управляет JDBC-ресурсами, Spring связывает операции с транзакцией Service.
schema.sql и data.sql создают таблицу и добавляют отсутствующие исходные SKU.
Веб-страниц и отдельного Java-клиента нет: клиентом служит Postman или IDEA HTTP Client.

## Запуск через IDEA
1. Откройте папку с pom.xml, выберите JDK 25 и загрузите Maven.
2. Реализуйте 10 TODO. Код вне задания, интерфейсы, SQL и тесты не меняйте.
3. Запустите Lab09Application.main. Working directory — папка с pom.xml ($PROJECT_DIR$).
4. Дождитесь Started Lab09Application. Сервер: http://127.0.0.1:8080.
   Он продолжает работать, пока вы не нажмёте Stop. При занятом порте остановите старый запуск.
5. GET http://127.0.0.1:8080/api/products можно открыть в браузере.
   Остальные методы проверьте в Postman: Import → lab09.postman_collection.json,
   затем запускайте запросы по порядку. Коллекция сама сохраняет ID созданного товара.
   baseUrl уже задан, сервер нужно запустить отдельно. Runner выполняет проверки статусов.
6. Альтернатива: requests.http в IDEA с HTTP Client (если доступен). После POST замените
   @productId на ID из ответа; не используйте случайный ID 1 для создания своего товара.
7. Тесты: правой кнопкой src/test/java → Run Tests. Они используют H2 в памяти и случайный
   HTTP-порт; не требуют запущенного main и не меняют data/lab09.mv.db.
8. Commit и Push через IDEA. Не добавляйте target, data и .idea; .gitignore включён.

## Контракт
GET /api/products → 200, массив по id; пустой результат — [].
GET /api/products/{id} → 200 с DTO либо 404.
POST /api/products → 201 с DTO и Location: /api/products/{id}.
PUT /api/products/{id} → 200; полная замена четырёх полей, создание при отсутствии запрещено.
PATCH /api/products/{id}/stock → 200, тело {"delta":-3}; итоговый DTO.
DELETE /api/products/{id} → 204 без тела; отсутствующий товар → 404.
Тело POST/PUT: {"sku":"LAB-001","name":"Товар","price":12.30,"quantity":10}.
SKU обязателен, только A–Z, 0–9 и дефис, длина 3..20, регистр не меняется.
name обязателен, не blank, максимум 100; сохраняется как передан, без trim.
price обязателен, BigDecimal, от 0.01 до 99999999.99, не более 8 целых и 2 дробных цифр.
quantity обязателен, целое 0..1000000. DTO использует Integer для различения null и 0.
delta обязателен, целое -1000000..1000000; нулевое изменение — бизнес-конфликт 409.
Итог остатка должен быть 0..1000000; нехватка/переполнение → 409 без изменения данных.
Повтор SKU при POST/PUT → 409. PUT своего SKU разрешён. Деньги не хранить в double.

Ошибки из задания имеют JSON: {"status":404,"code":"NOT_FOUND","message":"...","fieldErrors":{}}.
400 VALIDATION_ERROR — нарушения DTO; fieldErrors содержит имя поля и одну непустую ошибку.
Текст локализованных validation-сообщений и порядок ключей не фиксированы.
400 BAD_REQUEST — повреждённый JSON, неизвестное поле, неверный тип ID, дробь в quantity.
404 NOT_FOUND — отсутствует товар, включая PUT/PATCH/DELETE.
409 CONFLICT — повтор SKU, нулевая delta или недопустимый итог остатка.
405/415 формирует Spring; единый ApiError для этих и прочих технических ошибок не требуется.
Не перехватывайте все Exception с возвратом 400: ошибка сервера не становится ошибкой клиента.

## Десять TODO
1. ProductRequest: добавить @NotBlank/@Pattern, @Size, @NotNull, @DecimalMin/@DecimalMax/@Digits,
   @Min/@Max по контракту. StockRequest уже готов.
2. ProductService.create: insert, ProductResponse.from, DuplicateKeyException → ConflictException.
3. ProductService.update: false → NotFoundException; повтор SKU → ConflictException; вернуть get(id).
4. ProductService.changeStock: сначала get(id), затем запрет delta==0; false от changeStock →
   ConflictException; вернуть обновлённый DTO. Условный UPDATE остатка уже реализован в Repository.
5. ProductController.create: service.create и ResponseEntity.created(URI).body(result).
6. ProductController.update: передать id и request в Service и вернуть ResponseEntity.ok.
7. ProductController.changeStock: вызвать Service, вернуть 200 и DTO.
8. ApiExceptionHandler.notFound: 404, NOT_FOUND, ex.getMessage(), пустая карта.
9. ApiExceptionHandler.conflict: 409, CONFLICT, ex.getMessage(), пустая карта.
10. ApiExceptionHandler.validation: из getBindingResult().getFieldErrors() собрать карту,
    putIfAbsent при нескольких ошибках поля; 400, VALIDATION_ERROR и понятное сообщение.

Аннотации маршрутов, @Valid, DI и @Transactional предоставлены; объясните их на защите.
В Controller нет SQL и правил остатка. В Service нет HTTP-статусов и ResponseEntity.
Сервисный контракт предполагает прошедший validation DTO; основная граница входа — HTTP.
Транзакцию создаёт Spring, вручную commit/rollback в Service писать не нужно.
В этом задании нет JPA, Spring Security, авторизации, пагинации, фронтенда или деплоя.

## Данные
Файловая H2: jdbc:h2:file:./data/lab09, sa, пустой пароль (локальный учебный запуск).
Первый запуск: PEN-001 Ручка 2.50/100, BOOK-001 Блокнот 7.90/20.
ID генерирует БД, не полагайтесь на фиксированный ID после изменений или перезапуска.
Повторный запуск не сбрасывает существующие SKU, но заново добавляет отсутствующие исходные SKU.
Для проверки сохранения создайте свой SKU, остановите main, запустите снова и выполните GET по ID.
