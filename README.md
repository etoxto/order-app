## Клонирование репозитория

Клонируйте проект вместе с submodules:

```bash
git clone --recurse-submodules https://github.com/etoxto/order-app.git
```

Если репозиторий уже клонирован без submodules, выполните:

```bash
git submodule update --init --recursive
```

## Запуск

```bash
docker compose up -d --build
```

## Проверка API

### IntelliJ IDEA HTTP Client

```http
###
POST http://localhost:8080/order-api/orders
Content-Type: application/json

{
  "customerId": 1,
  "deliveryAddress": "test1"
}
```
```http
###
GET http://localhost:8080/order-processor/orders/96c65763-8c03-4cac-b1df-3b81797198a2
```

### curl

```bash
curl -X POST http://localhost:8080/order-api/orders \
  -H "Content-Type: application/json" \
  -d '{"customerId":1,"deliveryAddress":"test1"}'
```


```bash
curl http://localhost:8080/order-processor/orders/96c65763-8c03-4cac-b1df-3b81797198a2
```
