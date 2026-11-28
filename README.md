# FileVault

A cross-device file sharing application using ASP.NET MVC 5 (.NET Framework 4.8), ASP.NET Web Forms (.NET Framework 4.8), ASP.NET Core Web API (.NET 10), .NET Standard 2.0, ADO.NET, SQL Server LocalDB, Bootstrap 5 and vanilla JavaScript.

## Projects
- `src/FileVault.Shared`: DTOs, enums, PBKDF2 and cryptographic token helpers.
- `src/FileVault.CoreAPI`: REST API, ADO.NET repositories, streamed upload and HTTP Range media endpoints.
- `src/FileVault.WebMVC`: login, dashboard, upload progress, folders, QR share modal and public share page.
- `src/FileVault.WebForms`: admin dashboard, user management, activity logs and share moderation.

## Database setup
```powershell
sqlcmd -S "(localdb)\MSSQLLocalDB" -i .\database\schema.sql -b
sqlcmd -S "(localdb)\MSSQLLocalDB" -i .\database\seed-data.sql -b
```
Seed accounts:
- Admin: `admin@filevault.local` / `Admin@123`
- Demo user: `user@filevault.local` / `User@123`

## Run locally
1. Run the database setup commands above once. Open `src/FileVault.slnx` in Visual Studio 2026; use the **FileVault - MVC + API** multi-project launch profile.
2. Press **F5**. The API listens on `http://127.0.0.1:5080` for local MVC requests. Open the MVC login page and sign in with `user@filevault.local` / `User@123`.
3. The upload picker accepts any file type (up to 2 GB per file). Uploads go to the laptop's `C:\FileVaultStorage` directory. Create a share link for transfers to another device.

## Transfer over the same Wi-Fi
IIS Express is configured to serve the MVC site on LAN HTTP port **61750**. On the laptop, run the following once in **Administrator PowerShell** to reserve that URL and allow it through Windows Firewall on a Private network:
```powershell
netsh http add urlacl url=http://*:61750/ user="$env:USERDOMAIN\$env:USERNAME"
New-NetFirewallRule -DisplayName "FileVault MVC LAN 61750" -Direction Inbound -Protocol TCP -LocalPort 61750 -Profile Private -Action Allow
```
Find the laptop's local IPv4 address with `Get-NetIPAddress -AddressFamily IPv4`. Confirm the Windows network profile is **Private**, restart Visual Studio/IIS Express, and open `http://<laptop-ip>:61750/Account/Login` on both devices. Sign in on the receiving device to upload files, or create a share from the laptop and open its link/scan its QR code on the other device. Links created from `localhost` are converted to a laptop LAN address automatically. The devices must be on the same reachable network; guest Wi-Fi may block device-to-device traffic.

This setup is for a trusted local network only. Do not expose the HTTP site to the public internet; use a properly configured HTTPS deployment for internet transfers. Never expose SQL Server or `C:\FileVaultStorage` publicly.

## Configuration
MVC `Web.config`:
```xml
<add key="CoreApiBaseUrl" value="http://127.0.0.1:5080" />
<httpRuntime targetFramework="4.8" maxRequestLength="2098176" executionTimeout="7200" />
```
API `appsettings.json`:
```json
{"ConnectionStrings":{"FileVaultDb":"Server=(localdb)\\MSSQLLocalDB;Database=FileVaultDB;Trusted_Connection=True;TrustServerCertificate=True"},"FileVault":{"StorageRoot":"C:\\FileVaultStorage","MaxUploadBytes":2147483648,"UploadBufferBytes":81920}}
```

## Security and storage
- Password/PIN secrets use PBKDF2 with 32-byte salts and 100,000 iterations.
- Share tokens are URL-safe 32-byte cryptographic random values.
- SQL uses parameterized `SqlConnection`, `SqlCommand`, `SqlDataReader` and `SqlTransaction` repositories.
- Files are stored as `C:\FileVaultStorage\{UserIdN}\{GuidN}.bin` with 80-KiB streamed buffers.
- Download/stream operations require owner or share authorization and support HTTP Range `206` responses.
