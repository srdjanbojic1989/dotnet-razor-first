# MiniWebApp

MiniWebApp je prva ASP.NET Core Razor Pages aplikacija u ovom repozitorijumu. Služi kao mala, kompletna web aplikacija za registraciju i prijavu korisnika, sa PostgreSQL bazom i cookie autentifikacijom.

## Uloga projekta

Projekat pokazuje kako se sklapa tipičan .NET web tok:

1. Korisnik otvara stranice u pregledaču.
2. Razor Pages obrađuju forme (registracija, login, logout).
3. Entity Framework Core čuva i čita korisnike iz PostgreSQL baze.
4. Cookie autentifikacija pamti prijavljenog korisnika i štiti Dashboard.

Ovo je učenje osnova: stranice, modeli, baza, hash lozinki i zaštićene rute. Aplikacija nije namenjena produkciji; nema uloga, reset lozinke, niti admin panela.

## Šta aplikacija radi

- **Početna stranica** (`/`) — javni uvod.
- **Registracija** (`/Register`) — kreira nalog sa username-om, imenom, prezimenom i lozinkom.
- **Prijava** (`/Login`) — proverava username i lozinku, pa postavlja cookie sesiju.
- **Dashboard** (`/Dashboard`) — vidi se samo posle prijave; prikazuje username i puno ime.
- **Odjava** (`/Logout`) — briše sesiju i vraća na početnu.
- **Privacy** (`/Privacy`) — statička stranica iz šablona.

Lozinke se **ne čuvaju u čitljivom obliku**. `PasswordHasher` pravi PBKDF2-SHA256 hash sa nasumičnim salt-om (100.000 iteracija). U bazi stoji zapis oblika `salt;hash`.

## Tehnologije

| Deo | Izbor |
| --- | --- |
| Runtime | .NET 10 |
| UI | ASP.NET Core Razor Pages + Bootstrap |
| ORM | Entity Framework Core |
| Baza | PostgreSQL 16 (Docker) |
| Auth | Cookie autentifikacija |
| Tajne | User Secrets za connection string; `.env` za Docker |

## Struktura

```
MiniWebApp/
├── Pages/                 # Razor stranice i PageModel klase
│   ├── Index.cshtml
│   ├── Register.cshtml
│   ├── Login.cshtml
│   ├── Logout.cshtml
│   ├── Dashboard.cshtml   # [Authorize]
│   └── Shared/_Layout.cshtml
├── Models/User.cs         # entitet korisnika
├── Data/AppDbContext.cs   # EF Core kontekst
├── Services/PasswordHasher.cs
├── Migrations/            # šema tabele Users
├── Program.cs             # servisi, auth, pipeline
├── docker-compose.yml     # PostgreSQL kontejner
├── .env.example           # primer Docker promenljivih
└── MiniWebApp.csproj
```

Tok podataka:

```
Pregledač → Razor Page → AppDbContext → PostgreSQL
                 ↓
         Cookie (prijava / odjava)
```

## Preduslovi

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (za PostgreSQL)
- EF Core CLI (jednom): `dotnet tool install --global dotnet-ef`

## Pokretanje

### 1. Baza u Dockeru

Kopiraj primer okruženja i postavi lozinku:

```powershell
Copy-Item .env.example .env
```

U `.env` zameni `POSTGRES_PASSWORD` svojom lozinkom. Zatim podigni bazu:

```powershell
docker compose up -d
```

PostgreSQL sluša na `localhost:5433` (port iz `.env`).

### 2. Connection string

Aplikacija čita `ConnectionStrings:DefaultConnection`. Lozinka mora da se poklopi sa `POSTGRES_PASSWORD` iz `.env`:

```powershell
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5433;Database=miniwebapp;Username=miniwebapp;Password=TVOJA_LOZINKA"
```

### 3. Migracije

```powershell
dotnet ef database update
```

Ovo kreira tabelu `Users`.

### 4. Aplikacija

```powershell
dotnet run
```

Otvori `https://localhost:7202` ili `http://localhost:5019`.

## Kako se koristi

1. Otvori **Register**, napravi nalog (username 3–50 karaktera, lozinka najmanje 6).
2. Otvori **Login** i prijavi se.
3. **Dashboard** je dostupan. Bez prijave te aplikacija šalje na Login.
4. **Logout** u navigaciji prekida sesiju.

Cookie sesija traje 8 sati i produžava se dok korisnik radi (`SlidingExpiration`).

## Model korisnika

Tabela `Users`:

| Kolona | Opis |
| --- | --- |
| `Id` | primarni ključ |
| `Username` | jedinstveno ime za prijavu (provera pri registraciji) |
| `PasswordHash` | PBKDF2 hash, ne originalna lozinka |
| `FirstName` | ime |
| `LastName` | prezime |
| `RegisteredAt` | vreme registracije (UTC) |

## Bezbednosne napomene za lokalni rad

- `.env` i User Secrets ne idu u git.
- Connection string ne stavljaj u `appsettings.json`.
- Ovo je lokalni demo: HTTPS redirect i cookie auth su uključeni, ali nema rate limitinga, lockout-a posle pogrešnih lozinki, niti potvrde emaila.

## Status

Učenje / prvi Razor projekat. Osnovni tok registracije, prijave i zaštićene stranice je implementiran.
