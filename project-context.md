# Project Context

## 1. Genel Proje Tanımı & Amaç

**TenantHub**, kiracı ve ev sahibi yönetimini merkezi olarak sağlayan bir gayrimenkul kira yönetim platformudur. Sistem; gayrimenkul, kiralama, ödeme, kullanıcı, rol ve yetki yönetimini uçtan uca tek bir platformda sunar.

**Temel işlevler:**
- Gayrimenkul kaydı ve takibi (kiracı ve ev sahibi atamasıyla birlikte)
- Kiralama sözleşmesi yönetimi
- Ödeme takibi
- Kullanıcı, rol ve yetki yönetimi (permission bazlı RBAC)

---

## 2. Modüller

| Modül | Repo | Teknoloji | Açıklama |
|---|---|---|---|
| `tenant-hub` | — | — | Genel proje bilgileri ve bağlamı |
| `tenant-hub-service` | `tenant-hub-service` | Java 21, Spring Boot 3, PostgreSQL | REST API, iş mantığı, veritabanı |
| `tenant-hub-web` | `tenant-hub-web` | React 19, TypeScript, Ant Design | Web yönetim paneli |
| `tenant-hub-mobile` | `tenant-hub-mobile` | Flutter 3, Dart, Riverpod | iOS & Android mobil uygulama |

---

## 3. Genel Mimari

- **Monorepo değil** — her katman ayrı repository'de geliştirilir
- **API-first** — tüm veri `tenant-hub-service` REST API üzerinden gelir; web ve mobil saf UI katmanlarıdır
- **JWT Auth** — `accessToken` (body) + `refreshToken` (httpOnly cookie) çiftiyle stateless kimlik doğrulama
- **Token yenileme** — 401 alındığında client-side interceptor (Axios / Dio) otomatik refresh dener; başarısızsa login'e yönlendirir
- **Permission-based UI** — menü öğeleri ve aksiyon butonları JWT payload'ındaki `permissions[]` dizisine göre koşullu render edilir
- **Server-side pagination** — tüm listeleme ekranlarında Spring Data `Page` formatı kullanılır (`content`, `totalElements`, `totalPages`, `size`, `number`)

---

## 4. Kullanıcı Rolleri & İzinler

### Roller
| Rol | Açıklama |
|---|---|
| `ADMIN` | Tam yetki |
| `MANAGER` | Yönetim yetkileri |
| `VIEWER` | Sadece okuma |

### İzin Konvansiyonu
`{KAYNAK}_{EYLEM}` formatı kullanılır. Her kaynak için `CREATE`, `READ`, `UPDATE`, `DELETE` eylemleri tanımlanmıştır.

| Kaynak | İzinler |
|---|---|
| Kullanıcılar | `USER_CREATE`, `USER_READ`, `USER_UPDATE`, `USER_DELETE` |
| Roller | `ROLE_CREATE`, `ROLE_READ`, `ROLE_UPDATE`, `ROLE_DELETE` |
| Yetkiler | `PERMISSION_CREATE`, `PERMISSION_READ`, `PERMISSION_UPDATE`, `PERMISSION_DELETE` |
| Gayrimenkuller | `REAL_ESTATE_CREATE`, `REAL_ESTATE_READ`, `REAL_ESTATE_UPDATE`, `REAL_ESTATE_DELETE` |
| Kiralamalar | `RENT_CREATE`, `RENT_READ`, `RENT_UPDATE`, `RENT_DELETE` |
| Ödemeler | `PAYMENT_CREATE`, `PAYMENT_READ`, `PAYMENT_UPDATE`, `PAYMENT_DELETE` |
| Kiracılar | `TENANT_READ` |

### Auth Akışı
- `POST /api/v1/auth/login` → `accessToken` (body) + `refreshToken` (httpOnly cookie)
- `POST /api/v1/auth/refresh` → cookie'den refreshToken okur, yeni token çifti döner
- `POST /api/v1/auth/logout` → refreshToken cookie'yi siler
- JWT claim'leri: `sub`, `roles[]`, `permissions[]`

---

## 5. Mevcut Modüller & Özellikler

| Modül | tenant-hub-service | tenant-hub-web | tenant-hub-mobile |
|---|---|---|---|
| Auth (Login/Refresh/Logout) | ✅ | ✅ | ✅ |
| Dashboard | — | ✅ | ✅ |
| Kullanıcılar | ✅ | ✅ | ✅ |
| Roller | ✅ | ✅ | ✅ |
| Yetkiler | ✅ | ✅ | ✅ |
| Gayrimenkuller | ✅ | ✅ | ✅ |
| Kiralamalar | ✅ | ✅ | ✅ |
| Ödemeler | ✅ | ✅ | ✅ |
| Kiracılar | — | 🔲 Placeholder | 🔲 Placeholder |
| Ayarlar | — | 🔲 Placeholder | 🔲 Placeholder |