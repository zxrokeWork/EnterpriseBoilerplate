# Enterprise .NET 8 Boilerplate - Step 1

This repository contains an enterprise-ready ASP.NET Core 8 boilerplate. This commit contains Step 1 of the generator flow: the solution and project skeleton.

What I added in this step:

- Solution file: EnterpriseBoilerplate.sln
- Directory.Build.props (common project settings)
- Project folders and .csproj files for:
  - src/EnterpriseApi.API
  - src/EnterpriseApi.Application
  - src/EnterpriseApi.Domain
  - src/EnterpriseApi.Infrastructure
  - src/EnterpriseApi.Persistence
  - src/EnterpriseApi.Identity
  - src/EnterpriseApi.Contracts
  - src/EnterpriseApi.Shared
  - src/EnterpriseApi.Common
  - src/EnterpriseApi.Worker
- Tests projects:
  - tests/EnterpriseApi.UnitTests
  - tests/EnterpriseApi.IntegrationTests
- Minimal Program.cs for API and Worker so the solution builds

Next steps (after you confirm):

- Step 2: Generate the Domain layer (entities, value objects, domain services, interfaces) following Clean Architecture and DDD. Each file will include documentation and comments.

Notes:
- I pushed these files to the `main` branch.
- If you prefer a different branch name, tell me and I will create one and move the changes there.

