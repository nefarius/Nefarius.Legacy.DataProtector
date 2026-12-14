# <img src="assets/NSS-128x128.png" align="left" />Nefarius.Legacy.DataProtector

[![.NET](https://github.com/nefarius/Nefarius.Legacy.DataProtector/actions/workflows/build.yml/badge.svg)](https://github.com/nefarius/Nefarius.Legacy.DataProtector/actions/workflows/build.yml)
[![Nuget](https://img.shields.io/nuget/v/Nefarius.Legacy.DataProtector)](https://www.nuget.org/packages/Nefarius.Legacy.DataProtector/)
[![Nuget](https://img.shields.io/nuget/dt/Nefarius.Legacy.DataProtector)](https://www.nuget.org/packages/Nefarius.Legacy.DataProtector/)

[ASP.NET Data Protection](https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/introduction?view=aspnetcore-9.0)
key store using EF (Legacy and Core).

## Motivation

Recently I was tasked with the challenge of starting migrating an ASP.NET 4 MVC monolith over to the sacred .NET core
universe.
Since [no direct upgrade paths exist](https://learn.microsoft.com/en-us/aspnet/core/migration/proper-to-2x/?view=aspnetcore-9.0),
a common strategy is to gradually migrate over app logic to a new backend-frontend-combination while keeping the old app
on life support and incorporated with the new software stack.
A major pain-point is modernizing authentication and giving users an acceptable SSO experience.
One such strategy
is [shared auth cookies](https://learn.microsoft.com/en-us/aspnet/core/security/cookie-sharing?view=aspnetcore-9.0)
between the ASP.NET Classic and Core apps.

Session cookies are encrypted by default, so both app environments need to have means to decrypt the session
details.
[ASP.NET Core Data Protection](https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/introduction?view=aspnetcore-9.0)
is used to offload encryption and decryption, and the key material can be shared by a common filesystem directory or
other means.

Since I already had to deal with EF (Core) and an MS SQL Server, I chose to backport an EF-based SQL Server backed key
repository consumable both in ASP.NET Classic and Core from a single class library.

## Supported frameworks

The package ships three assets. A newer runtime uses the nearest compatible asset, so .NET 9 runs the `net8.0` build and .NET 11 (and later) runs the `net10.0` build.

| App | Asset | Data Protection | Database |
| --- | --- | --- | --- |
| ASP.NET 4.x (`net472` and later) | `net472` | 10.0.x LTS | Entity Framework 6 |
| ASP.NET Core on .NET 8 or .NET 9 | `net8.0` | 8.0.x | EF Core 8.0.x |
| ASP.NET Core on .NET 10, .NET 11, and later | `net10.0` | 10.0.x LTS | EF Core 10.0.x |

Each asset stays on the servicing line of its own major. The next major is taken when a new target framework is added, for example `net12.0` once that LTS ships.

## Usage

The main advantage is getting SSO via shared cookies to work while not relying on a shared directory, but SQL database
instead.
The example below assumes you have an ASP.NET Core backend playing reverse proxy to a legacy ASP.NET 4.x app
and share the user session via cookie that gets decrypted via the DB-backed keys.

> [!NOTE]
> The `DataProtectionKeys` table is created automatically on first use when the connection string has
> `CREATE TABLE` permission. If the table already exists the check is a no-op. If creation fails
> (e.g. a least-privilege connection string that lacks DDL rights), a warning is emitted at `Warning`
> level via the application's `ILogger` pipeline (ASP.NET Core resolves the `ILoggerFactory` from DI
> automatically; on .NET Framework pass an optional `loggerFactory` parameter, otherwise it falls back
> to `System.Diagnostics.Trace`), and startup continues. This means a missing `CREATE TABLE`
> permission will now appear in your structured log output rather than being silently discarded.
>
> **Recommended for least-privilege logins:** pre-create the table once using
> [`SQL_CreateTable.sql`](src/SQL_CreateTable.sql), grant the runtime login only
> `SELECT`, `INSERT`, and `UPDATE` on `dbo.DataProtectionKeys`, then pass
> `ensureTableCreated: false` to any entry point to opt out of DDL entirely.

### ASP.NET Core (.NET 8+)

```csharp
builder.Services.AddDbContext<DataProtectionDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DataProtection")));

builder.Services.AddDataProtection()
    // Table is created automatically if it does not exist and the login has CREATE TABLE permission.
    // Pass ensureTableCreated: false to opt out.
    .PersistKeysToSqlServer(builder.Configuration.GetConnectionString("DataProtection")!)
    .SetApplicationName("iis-app-name");

// example to use SSO via shared cookie with ASP.NET 4 
builder.Services.AddAuthentication(options =>
    {
        options.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
    })
    // Shared cookie authentication
    .AddCookie(options =>
    {
        options.Cookie.Name = ".AspNet.SharedCookie";
        options.Cookie.SameSite = SameSiteMode.Lax;
        options.Cookie.Path = "/";
        options.Cookie.HttpOnly = true;
        options.Cookie.IsEssential = true;
        options.ExpireTimeSpan = TimeSpan.FromMinutes(120);
    })
```

### ASP.NET 4 (.NET Framework)

If your web app doesn't yet use OWIN
you [need to add it first](https://learn.microsoft.com/en-us/aspnet/aspnet/overview/owin-and-katana/getting-started-with-owin-and-katana) ([video guide](https://www.youtube.com/watch?v=q5Tb5zZelxc&t=13s))
for this example to work!

```csharp
// assumes OwinStartup is used

string connectionString = ConfigurationManager.ConnectionStrings["DataProtection"].ConnectionString;

app.UseCookieAuthentication(new CookieAuthenticationOptions
{
    AuthenticationType = CookieAuthenticationDefaults.AuthenticationType,
    CookieName = ".AspNet.SharedCookie",
    CookieSameSite = SameSiteMode.Lax,
    SlidingExpiration = true,
    ExpireTimeSpan = TimeSpan.FromMinutes(120),
    TicketDataFormat = new AspNetTicketDataFormat(
        new DataProtectorShim(
            // Table is created automatically if it does not exist and the login has CREATE TABLE permission.
            // Pass ensureTableCreated: false to opt out.
            SqlDataProtectionProvider.Create(connectionString, "iis-app-name")
                .CreateProtector(
                    "Microsoft.AspNetCore.Authentication.Cookies.CookieAuthenticationMiddleware",
                    "Cookies",
                    "v2"))),
    CookieManager = new ChunkingCookieManager()
});
```

> [!IMPORTANT]
> The values `.AspNet.SharedCookie` and `iis-app-name` used here need to match across web projects that share the same
> cookie(s)!

## Documentation

[Link to API docs](docs/index.md).

## Sources & 3rd party credits

- [Key storage providers in ASP.NET Core / Entity Framework Core](https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/implementation/key-storage-providers?view=aspnetcore-8.0&tabs=visual-studio#entity-framework-core)
