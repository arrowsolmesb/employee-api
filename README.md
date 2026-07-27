# Employee API (Mule 4)

A simple CRUD REST API for managing employees, built with MuleSoft (Mule 4 / Anypoint Studio) using RAML + APIkit and an in-memory Object Store (no external DB required).

## Project layout

```
employee-api/
├── pom.xml                                  # Maven project (mule-application packaging)
├── mule-artifact.json                       # Mule application descriptor
├── src/main/resources/api/employee-api.raml # API spec (RAML 1.0)
├── src/main/mule/
│   ├── employee-api.xml                     # HTTP listener + APIkit router + error handling
│   └── employee-implementation.xml          # Flow implementations for each RAML operation
└── src/test/munit/employee-api-test-suite.xml
```

## Endpoints

| Method | Path                    | Description          |
|--------|-------------------------|-----------------------|
| GET    | /api/employees          | List all employees   |
| POST   | /api/employees          | Create an employee    |
| GET    | /api/employees/{id}     | Get employee by id    |
| PUT    | /api/employees/{id}     | Update employee by id |
| DELETE | /api/employees/{id}     | Delete employee by id |

Employee JSON shape:

```json
{
  "id": "generated-uuid",
  "firstName": "Jane",
  "lastName": "Doe",
  "email": "jane.doe@example.com",
  "department": "Engineering",
  "title": "Software Engineer"
}
```

## Run it

Requires Anypoint Studio (or the Mule runtime + Maven) with Mule 4.6.x.

```bash
mvn clean package
mvn mule:run
```

The API listens on `http://localhost:8081/api`. APIkit console is available at `http://localhost:8081/console`.

### Try it

```bash
# Create
curl -X POST http://localhost:8081/api/employees \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Jane","lastName":"Doe","email":"jane.doe@example.com","department":"Engineering","title":"Software Engineer"}'

# List
curl http://localhost:8081/api/employees

# Get by id
curl http://localhost:8081/api/employees/<id>

# Update
curl -X PUT http://localhost:8081/api/employees/<id> \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Jane","lastName":"Doe","email":"jane.doe@example.com","department":"Engineering","title":"Senior Software Engineer"}'

# Delete
curl -X DELETE http://localhost:8081/api/employees/<id>
```

## Notes

- Storage is an in-memory, non-persistent Object Store (`employeeStore`), so data resets on app restart. Swap `persistent="false"` for a persistent Object Store, or wire in a real database connector, for production use.
- MUnit tests live in `src/test/munit` and run via `mvn test`.