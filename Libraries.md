Project Name | Dependency | Type
-- | -- | --
LagDaemon.YAMUD.Api | Castle.Core (5.1.1) | NuGet
  | FluentResults (3.15.2) | NuGet
  | Microsoft.AspNetCore.Cors (2.2.0) | NuGet
  | Microsoft.EntityFrameworkCore (9.0.0-preview.2.24128.4) | NuGet
  | Microsoft.EntityFrameworkCore.Tools (9.0.0-preview.2.24128.4) | NuGet
  | PrivateAssets: all | NuGet
  | IncludeAssets: runtime; build; native; contentfiles; analyzers; buildtransitive | NuGet
  | Npgsql.EntityFrameworkCore.PostgreSQL (9.0.0-preview.2) | NuGet
  | NRules (0.9.4) | NuGet
  | NRules.Fluent (0.9.4) | NuGet
  | LagDaemon.YAMUD.Model (LagDaemon.YAMUD.Model.csproj) | Project Reference
LagDaemon.YAMUD.Automation | FluentResults (3.15.2) | NuGet
  | FluentResults.Extensions.FluentAssertions (2.1.1) | NuGet
  | IronPython (3.4.1) | NuGet
  | IronRuby (1.1.3) | NuGet
  | LagDaemon.YAMUD.Model (LagDaemon.YAMUD.Model.csproj) | Project Reference
LagDaemon.YAMUD.ChatterBot | LagDaemon.YAMUD.Automation (LagDaemon.YAMUD.Automation.csproj) | Project Reference
  | LagDaemon.YAMUD.Model (LagDaemon.YAMUD.Model.csproj) | Project Reference
  | LagDaemon.YAMUD.WebAPI (LagDaemon.YAMUD.WebAPI.csproj) | Project Reference
LagDaemon.YAMUD.ClientConsole | IronPython (3.4.1) | NuGet
  | LagDaemon.ReadLine (2.0.2) | NuGet
  | Microsoft.AspNetCore.SignalR.Client (8.0.3) | NuGet
  | Microsoft.AspNetCore.SignalR.Client.Core (8.0.3) | NuGet
  | Microsoft.Extensions.Configuration (8.0.0) | NuGet
  | Microsoft.Extensions.Configuration.Json (8.0.0) | NuGet
  | Microsoft.Extensions.Configuration.UserSecrets (6.0.1) | NuGet
  | Microsoft.Extensions.DependencyInjection (8.0.0) | NuGet
  | Microsoft.Extensions.Http (8.0.0) | NuGet
  | NRules (0.9.4) | NuGet
  | NRules.Fluent (0.9.4) | NuGet
  | Polly.Core (8.3.1) | NuGet
  | System.Net.Http (4.3.4) | NuGet
LagDaemon.YAMUD.Desltop | Microsoft.Extensions.DependencyInjection (9.0.0-preview.3.24172.9) | NuGet
  | LagDaemon.YAMUD.Model (LagDaemon.YAMUD.Model.csproj) | Project Reference
LagDaemon.YAMUD.GameRulesEngine | NRules (0.9.4) | NuGet
  | NRules.Fluent (0.9.4) | NuGet
  | LagDaemon.YAMUD.API (LagDaemon.YAMUD.API.csproj) | Project Reference
  | LagDaemon.YAMUD.Model (LagDaemon.YAMUD.Model.csproj) | Project Reference
LagDaemon.YAMUD.GameRulesEngine.Tests | Microsoft.NET.Test.Sdk (17.6.0) | NuGet
  | NRules (0.9.4) | NuGet
  | NUnit (3.13.3) | NuGet
  | NUnit3TestAdapter (4.2.1) | NuGet
  | NUnit.Analyzers (3.6.1) | NuGet
  | coverlet

