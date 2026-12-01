# e-nowshop-api-order

Order service of the e-nowshop e-commerce study project: shopping cart, shipping quotes, order creation with Pix payment and payment webhook handling. See the overview in [e-nowshop-api-user](https://github.com/GustavoSwDaniel/e-nowshop-api-user).

Status: academic/study project, not production.

## Architecture

FastAPI application with layers per feature (`endpoints/cars`, `orders`, `quotes`: controller, service, repository, schema), dependency injection and domain clients.

- Cart: stored in MongoDB (`Car` document from `e-nowshop-models`).
- Orders and order items: PostgreSQL (SQLAlchemy async, models from `e-nowshop-models`).
- Shipping: SOAP call to the Correios price/deadline service (`zeep`), origin postal code from configuration.
- Payment: Pix payment created through `e-nowshop-payment` (Mercado Pago API). The order stores the QR code data and a generated PubNub channel id.
- On the Mercado Pago webhook, the order is marked `approved`, a PubNub message is published to the order's channel (so the frontend can update) and the Celery task `decrement_product_of_inventory` (from `e-nowshop-tasks`) is queued.

## Tech stack

Python 3.8, FastAPI, SQLAlchemy, Motor/MongoEngine, zeep, PubNub, dependency-injector, Keycloak JWT verification, Docker, Jenkins.

## Project structure

```
src/app.py, src/config.py
src/enowshop/endpoints/{cars,orders,quotes}/
src/enowshop/domain/correios/      Correios SOAP client
src/enowshop/infrastructure/       DI container, SQL/Mongo/Redis access
cid/                               Kubernetes manifests
Dockerfile, Jenkinsfile
```

## How to run

The `Dockerfile` installs `requirements.txt` from a private package index and runs `python app.py` (uvicorn on port 8081):

```
docker build -t e-nowshop-api-order .
```

Settings are read from environment variables in `src/config.py` (PostgreSQL, MongoDB, Redis, Keycloak public key, PubNub keys, origin postal code, Correios URL). PostgreSQL, MongoDB and the payment credentials are required to exercise the flows.

## Endpoints

- Cart: `POST /car/{uuid}`, `GET /car`, `PUT /car`, `PUT|DELETE /car/item/{item_uuid}`, `GET /car/lenght`
- Quotes: `POST /calc/frete/{uuid_address}`
- Orders: `POST /orders`, `POST /orders/calc`, `GET /orders/{order_uuid}`, `GET /orders` (filters `status`, `expirate`, `limit`, `offset`), `GET /order/user`, `PATCH /orders/{order_uuid}/status`, `POST /orders/webhook`, `PATCH /orders/{order_id}/products/decrement`, `GET /orders/{order_uuid}/products`

## Limitations

- Only Pix payment is implemented (the credit card provider is an interface).
- Several endpoints have no authentication (`GET /orders`, `PATCH .../status`, webhook, decrement); the webhook does not validate the Mercado Pago signature.
- `GET /order/user` uses a fixed user id in the controller instead of the authenticated user.
- `GET /orders/{order_uuid}` is a stub.
- Image build depends on a private package index; no tests are included.
- The repository also contains committed IDE files and Python bytecode.
