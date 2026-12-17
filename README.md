# Student Records API

An educational ASP.NET Core project for exploring how HTTP requests become SQL Server queries. The API stores a student's name, email address and age. Use synthetic records in a local development environment.

## Request flow

`AlunosController` handles routing and HTTP responses. Each request resolves a scoped `IAlunoService` implemented by `AlunosService`. The service queries the `Alunos` table through `AppDbContext` and persists changes with Entity Framework Core. The initial migration lives in `AlunosApi2/Migrations`.

## Run locally

Use the original .NET 6 SDK and runtime, SQL Server and EF Core tooling 6.0.5. This legacy sample has no authentication layer. Keep it off the public internet.

From the repository root in PowerShell, with SQL Server LocalDB installed on Windows:

```powershell
cd AlunosApi2
dotnet restore
# Skip installation if the matching tool is already installed.
dotnet tool install --global dotnet-ef --version 6.0.5
$env:ConnectionStrings__DefaultConnection = 'Server=(localdb)\MSSQLLocalDB;Database=StudentRecordsDemo;Integrated Security=True'
$env:ASPNETCORE_ENVIRONMENT = 'Development'
dotnet ef database update
dotnet run --no-launch-profile --urls "https://localhost:7143"
```

Use a trusted local development certificate. For a different SQL Server instance, supply its connection through the same environment variable. Never commit credentials. Open [Swagger UI](https://localhost:7143/swagger) in Development to try the endpoints.

## HTTP endpoints

| Method | Path | Behavior |
| --- | --- | --- |
| GET | `/api/Alunos` | List students |
| GET | `/api/Alunos/AlunoPorNome?nome=Ana` | Match names containing the query text |
| GET | `/api/Alunos/{id}` | Look up an integer ID |
| POST | `/api/Alunos` | Create a record |
| PUT | `/api/Alunos/{id}` | Update a record using the same ID in the body and URL |
| DELETE | `/api/Alunos/{id}` | Remove a record |

Example POST body:

```json
{ "nome": "Ana", "email": "ana@example.com", "idade": 21 }
```

The model requires a name (up to 80 characters) and a valid email address (up to 100 characters). For a manual check, create the example, retrieve its returned ID, then delete the record and check that lookup returns 404. No automated test project is included.
