# 🛡️ JWTAuthDotNet9

`JWTAuthDotNet9`, .NET 9 tabanlı, modern ve scalable bir JWT Authentication API’sidir. Temiz mimari ile yazılmış, extensible yapıya sahiptir. Hem öğrenmek isteyenler hem de production projelerinde temel auth yapısı kurmak isteyenler için güzel bir başlangıç sunar.

## 🚀 Özellikler

- ✅ .NET 9 ile geliştirilmiş (preview)
- 🔐 JWT Authentication & Authorization
- 🔄 Refresh Token mekanizması
- 👥 Role-Based Access Control
- 🧱 Clean Architecture Pattern
- 🗂️ Entity Framework Core ile veri erişimi
- 🧪 Swagger UI üzerinden test imkanı


## 🛠️ Kurulum

```bash
git clone https://github.com/kullaniciadi/JWTAuthDotNet9.git
cd JWTAuthDotNet9
```

1. **Gerekli paketleri yükle:**
```bash
dotnet restore
```

2. **Veritabanını oluştur:**
```bash
dotnet ef database update
```

> `appsettings.json` veya `appsettings.Development.json` içinde connection string'i kendi veritabanına göre düzenlemeyi unutma.

3. **Projeyi çalıştır:**
```bash
dotnet run
```

Swagger'a git → `https://localhost:5001/swagger`

## 📦 Kullanılan Teknolojiler

| Teknoloji              | Açıklama               |
|------------------------|------------------------|
| ASP.NET Core 9         | API altyapısı          |
| Entity Framework Core  | ORM                    |
| JWT Bearer Auth        | Kullanıcı doğrulama    |
| Serilog                | Loglama                |
| Swagger (Swashbuckle)  | API dökümantasyonu     |

## 📸 Örnek Kullanım

### Kullanıcı Girişi (Login)

```http
POST /api/auth/login
Content-Type: application/json

{
  "username": "emin",
  "password": "123456"
}
```

Response:

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "4b89e7c1-1e0d-4a91..."
}
```

## 🔐 Rol Bazlı Erişim

```csharp
[Authorize(Roles = "Admin")]
[HttpGet("admin-only")]
public IActionResult AdminOnlyEndpoint()
{
    return Ok("You are admin!");
}
```

## ⚙️ Yapı & Mimarî

```
/JWTAuthDotNet9
│
├── Controllers/
├── Data/
├── Entities/
├── Migrations/
├── Models/
├── Services/
├── Program.cs
└── appsettings.json
```

## 🧼 TODO / Geliştirmeler

- [ ] Unit Test ekle
- [ ] Redis Cache ile token blacklist
- [ ] Email doğrulama ve şifre reset
- [ ] Dockerfile ve CI/CD pipeline

## 👨‍💻 Katkı Sağla

Pull request aç, issue bırak, projeye katkı sun. Kod güzel şeydir.
