dotnet ef migrations add InitialCreate --context ApplicationDbContext --startup-project ../CleanArchitecture.Mvc/
dotnet ef migrations add InitialCreate --context UniversityDbContext --startup-project ../../CleanArchitecture.UI.Mvc/CleanArchitecture.Mvc/

dotnet ef database update InitialCreate --startup-project ../Ordering.Api/
dotnet ef database update --context UniversityDbContext --startup-project ../../CleanArchitecture.UI.Mvc/CleanArchitecture.Mvc/