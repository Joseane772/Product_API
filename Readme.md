# Product API

REST API for a product inventory, written in C# with ASP.NET Core (.NET 8) and Amazon DynamoDB. For local development, DynamoDB runs through LocalStack.

I built it in 2024 as a one-week technical assessment for Sky Careers. It is a recruitment challenge, not commercial work. During the assessment the API also ran on AWS against a real DynamoDB table.


## Endpoints

| Method | Path | Result |
| --- | --- | --- |
| GET | `/api/products` | 200 with all products |
| GET | `/api/products/{id}` | 200 with the product, or 404 |
| POST | `/api/products` | 201 with the created product |
| PUT | `/api/products/{id}` | 204, or 404 |
| DELETE | `/api/products/{id}` | 204, or 404 |

A product has `id` (string), `name`, `price` (decimal), `description` and `stock` (integer).

## Architecture

```
ProductsController  ->  Repository  ->  IAmazonDynamoDB  ->  LocalStack (localhost:4566)
```

- `Controllers/ProductController.cs`: HTTP routes and status codes.
- `Data/Repository.cs`: DynamoDB operations. On first use it creates the `Products` table (hash key `id`) and adds two sample products.
- `Models/Product.cs`: the product model.
- `Program.cs`: dependency injection and Swagger (Development only).

All source paths are inside `Coding_challange/`.

## Run it locally

You need the .NET 8 SDK, Docker and Docker Compose.

```bash
git clone https://github.com/Joseane772/Product_API.git
cd Product_API/Coding_challange
docker compose -f docker/docker-compose.yml up -d
dotnet run --project Coding_challange.csproj
```

The API listens on `http://localhost:5097`, with Swagger UI at `http://localhost:5097/swagger`.

Note on LocalStack: the compose file uses the unpinned `localstack/localstack` image. Since March 2026, current LocalStack releases [require an auth token](https://blog.localstack.cloud/localstack-single-image-next-steps/). Either pin an image released before that change, or create a LocalStack account and pass `LOCALSTACK_AUTH_TOKEN` to the container in the compose file.

## Example requests

```bash
curl -X POST http://localhost:5097/api/products \
  -H "Content-Type: application/json" \
  -d '{"id": "abc-123", "name": "Sample", "price": 19.99, "description": "Sample product", "stock": 100}'

curl http://localhost:5097/api/products

curl -X PUT http://localhost:5097/api/products/abc-123 \
  -H "Content-Type: application/json" \
  -d '{"id": "abc-123", "name": "Updated", "price": 29.99, "description": "Updated description", "stock": 150}'

curl -X DELETE http://localhost:5097/api/products/abc-123
```

## Tests

`Coding_challange.Tests/RepositoryTests.cs` has 10 xUnit tests for `Repository`: create, read, update and delete, plus duplicate and missing-product cases. They are integration tests that need LocalStack running, and some of them delete every product in the local table.

```bash
dotnet test Coding_challange.Tests/Coding_challange.Tests.csproj
```

## Known limitations

- The endpoint and dummy credentials are hard-coded in `Program.cs`; the `DynamoDbConfiguration` section in `appsettings.json` does not change them.
- Creating a product with an existing `id` throws an exception (500) instead of returning 409.
- `price` is written and read using the machine's culture, so locales with a decimal comma are likely to fail.
- There are no controller tests.
