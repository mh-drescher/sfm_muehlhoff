# Muehlhoff.Shopfloor - Digitales Shopfloor-Management-System

Ein modernes Web-Projekt für digitales Shopfloorboard mit Adminbereich, Benutzer-/Rechtemanagement und digitalem Schichtbuch.

## 📋 Anforderungen (Installation)

Bevor Sie starten, installieren Sie bitte folgende Programme:

### 1. **Visual Studio Code** (oder Visual Studio Community)
   - Download: https://code.visualstudio.com/
   - Alternative: Visual Studio Community 2022 (https://visualstudio.microsoft.com/de/downloads/)

### 2. **.NET 8 SDK**
   - Download: https://dotnet.microsoft.com/download/dotnet/8.0
   - Verifyzen: `dotnet --version` in der Kommandozeile

### 3. **Node.js** (für Frontend)
   - Download: https://nodejs.org/ (LTS Version)
   - Verifyzen: `node --version` und `npm --version`

### 4. **Microsoft SQL Server** (Express oder Developer Edition)
   - Download: https://www.microsoft.com/de-de/sql-server/sql-server-downloads
   - Oder: **Docker** mit SQL Server Image (einfacher!)

### 5. **SQL Server Management Studio (SSMS)** - Optional aber empfohlen
   - Download: https://docs.microsoft.com/de-de/sql/ssms/download-sql-server-management-studio-ssms

## 🚀 Schnellstart

### Backend starten (ASP.NET Core)

```bash
# 1. In den Backend-Ordner navigieren
cd Backend/Muehlhoff.Shopfloor.API

# 2. Abhängigkeiten installieren (wird automatisch beim ersten Starten ausgeführt)
dotnet restore

# 3. Datenbank erstellen und Migrationen durchführen
dotnet ef database update

# 4. Backend starten
dotnet run
```

**Backend ist dann erreichbar unter:** `http://localhost:5000`

### Frontend starten (React)

```bash
# 1. In den Frontend-Ordner navigieren
cd Frontend/muehlhoff-shopfloor

# 2. Abhängigkeiten installieren
npm install

# 3. Frontend starten (öffnet automatisch im Browser)
npm start
```

**Frontend ist dann erreichbar unter:** `http://localhost:3000`

## 🗄️ Datenbank einrichten

### Option A: Mit Docker (EMPFOHLEN - am einfachsten)

```bash
# SQL Server Container starten
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=MyPassword123!" -p 1433:1433 -d mcr.microsoft.com/mssql/server:2022-latest

# Connection String in appsettings.json wird automatisch verwendet:
# "Server=localhost;Database=MuehlhoffShopfloor;User Id=sa;Password=MyPassword123!"
```

### Option B: Lokal installierte SQL Server

1. Öffnen Sie **SQL Server Management Studio (SSMS)**
2. Verbindung zum lokalen Server: `(local)` oder `.`
3. Neue Datenbank erstellen: `MuehlhoffShopfloor`
4. `appsettings.json` anpassen (siehe nächster Punkt)

### Option C: Windows Authentication (Intranet-Modus)

```
"ConnectionString": "Server=localhost;Database=MuehlhoffShopfloor;Integrated Security=true;TrustServerCertificate=true;"
```

## ⚙️ Konfiguration

Die Datei `Backend/Muehlhoff.Shopfloor.API/appsettings.json` enthält wichtige Einstellungen:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=MuehlhoffShopfloor;User Id=sa;Password=MyPassword123!;TrustServerCertificate=true;"
  },
  "Authentication": {
    "EnableWindowsAuth": true,
    "EnableJwtAuth": true
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  }
}
```

**Wichtige Einstellungen:**
- `ConnectionString`: Anpassen an Ihre lokale SQL Server Instanz
- `EnableWindowsAuth`: true = Automatische Anmeldung im Intranet
- `EnableJwtAuth`: true = Login-Screen für externe Zugriffe

## 🔐 Test-Login

### Intranet-Modus (automatisch):
- Sie werden automatisch angemeldet als Windows-Benutzer
- Benutzername: Ihr Windows-Benutzer (z. B. `FIRMA\b.drescher`)

### Externer Modus (Test-Benutzer):
- **Benutzername:** admin
- **Passwort:** admin123

Die Test-Benutzer werden beim ersten Starten automatisch erstellt (Seed-Daten).

## 📁 Wichtige Dateien für den Start

### Backend (ASP.NET Core)
- `Backend/Muehlhoff.Shopfloor.API/Program.cs` - Haupteinstiegspunkt
- `Backend/Muehlhoff.Shopfloor.API/appsettings.json` - Konfiguration
- `Backend/Muehlhoff.Shopfloor.Core/Data/ApplicationDbContext.cs` - Datenbankverbindung
- `Backend/Muehlhoff.Shopfloor.Core/Models/` - Datenbank-Modelle
- `Backend/Muehlhoff.Shopfloor.API/Controllers/` - API-Endpunkte

### Frontend (React)
- `Frontend/muehlhoff-shopfloor/src/index.tsx` - Haupteinstiegspunkt
- `Frontend/muehlhoff-shopfloor/src/App.tsx` - Haupt-Komponente
- `Frontend/muehlhoff-shopfloor/src/pages/` - Seiten (Shopfloor, Schichtbuch, Admin)
- `Frontend/muehlhoff-shopfloor/src/services/api.ts` - API-Kommunikation
- `Frontend/muehlhoff-shopfloor/src/context/AuthContext.tsx` - Authentifizierung

### Datenbank
- `Backend/Muehlhoff.Shopfloor.Core/Migrations/` - Datenbank-Änderungen
- `Backend/Muehlhoff.Shopfloor.Core/Data/SeedData.cs` - Test-Daten

## 🔧 Fehlersuche

**Problem: "Connection refused" beim Starten**
- Überprüfen Sie, ob die SQL Server läuft
- Prüfen Sie den Connection String in `appsettings.json`
- Mit Docker: `docker ps` - sollte den SQL Server Container zeigen

**Problem: "npm: command not found"**
- Node.js ist nicht installiert oder nicht im PATH
- Nach Installation von Node.js: Terminal neu öffnen

**Problem: "dotnet: command not found"**
- .NET SDK ist nicht installiert oder nicht im PATH
- Nach Installation: Terminal neu öffnen

**Problem: Migrationen fehlgeschlagen**
- `dotnet ef database drop` - Alte Datenbank löschen
- `dotnet ef database update` - Neu erstellen

## 📚 Projektstruktur

```
Muehlhoff.Shopfloor/
├── Backend/
│   ├── Muehlhoff.Shopfloor.API/           # ASP.NET Core Web API
│   │   ├── Controllers/                   # API-Endpunkte
│   │   ├── Program.cs                     # Konfiguration
│   │   └── appsettings.json               # Einstellungen
│   └── Muehlhoff.Shopfloor.Core/          # Geschäftslogik & Datenbank
│       ├── Models/                        # Datenbank-Modelle
│       ├── Data/                          # Entity Framework
│       └── Migrations/                    # Datenbank-Migrationen
├── Frontend/
│   └── muehlhoff-shopfloor/               # React + TypeScript
│       ├── src/
│       │   ├── pages/                     # Seiten-Komponenten
│       │   ├── components/                # Wiederverwendbare Komponenten
│       │   ├── services/                  # API-Services
│       │   ├── context/                   # React Context (Auth, etc.)
│       │   └── App.tsx                    # Hauptkomponente
│       └── package.json                   # Abhängigkeiten
└── README.md                              # Diese Datei
```

## ✅ Erste Schritte

1. ✅ Repository klonen: `git clone https://github.com/mh-drescher/sfm_muehlhoff.git`
2. ✅ SQL Server starten (Docker oder lokal)
3. ✅ Backend starten: `dotnet run` im Backend-Ordner
4. ✅ Frontend starten: `npm start` im Frontend-Ordner
5. ✅ Browser öffnen: `http://localhost:3000`
6. ✅ Mit Test-Benutzer anmelden

## 🎯 MVP-Funktionen (Version 1)

- ✅ Benutzer & Rollen (Admin, DepartmentAdmin, Supervisor, User, Viewer)
- ✅ Abteilungen verwalten
- ✅ Digitales Shopfloorboard (Kategorien: Sicherheit, Qualität, Leistung, Störungen, Maßnahmen, Hinweise)
- ✅ Digitales Schichtbuch
- ✅ Windows Authentication (Intranet)
- ✅ JWT Authentication (Extern/Internet)
- ✅ Admin-Bereich
- ✅ Rollen- und abteilungsbasierte Rechte

## 🚧 Nächste Schritte (Future)

- [ ] Authentifizierung vollständig testen
- [ ] Validierung in Frontend & Backend
- [ ] Error-Handling verbessern
- [ ] Tests schreiben
- [ ] Weitere Module pro Abteilung
- [ ] Benachrichtigungen
- [ ] Audit-Logging

## 📞 Hilfe & Support

Bei Fragen oder Problemen:
- Lesen Sie die Kommentare im Code (TODO-Kommentare zeigen offene Punkte)
- Prüfen Sie die Browser-Konsole (F12) auf Fehler
- Prüfen Sie die Terminal-Ausgabe des Backends auf Fehler

---

**Viel Spaß beim Entwickeln!** 🚀
