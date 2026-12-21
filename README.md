# Plesna škola

Klijent-server aplikacija za evidenciju rada plesne škole (učenici, profesori, časovi, evidencije časova, sertifikati). Nastala u okviru predmeta **Projektovanje softvera**, a proširena u okviru predmeta **Softverski alati**.

## Tehnologije

- Java 17
- MySQL
- Maven (višemodulni projekat)
- JUnit 5 (Jupiter) + EasyMock
- GSON (JSON)
- Git (GitHub Flow)

## Arhitektura

- **Klijent:** MVC obrazac.
- **Server:** slojevi kontroler → sistemske operacije → repository → baza.
- **Komunikacija:** soketi, razmena serijalizovanih objekata (`ObjectInputStream` / `ObjectOutputStream`).
- **Sistemske operacije** nasleđuju `ApstraktnaSO` (Template Method): `preduslov` → `connect` → `izvrsiOperaciju` → `commit` (ili `rollback`) → `disconnect`.
- **Validacija** postoji u dva sloja: u setterima domenskih klasa (štiti objekat) i u metodi `preduslov` sistemskih operacija (štiti operaciju).

## Struktura projekta

```
plesna-skola/
├── pom.xml          # roditeljski pom (dependencyManagement, verzije)
├── zajednicki/      # domenske klase i klase za komunikaciju
├── server/          # sistemske operacije, repository, serverska aplikacija
│   └── config/
│       └── config.properties   # konfiguracija baze
├── klijent/         # klijentska aplikacija
└── baza.sql         # SQL skripta za inicijalizaciju baze
```

Zavisnosti između modula: `server` i `klijent` zavise od `zajednicki`.

## Pokretanje

1. Pokrenuti MySQL (npr. preko XAMPP-a) i importovati `baza.sql`.
2. Proveriti `server/config/config.properties` (podrazumevano: `localhost:3306`, korisnik `root`, bez lozinke, baza `plesna_skola`).
3. Pokrenuti serversku aplikaciju (radni direktorijum mora biti modul `server`, zbog relativne putanje do `config/config.properties`).
4. Pokrenuti klijentsku aplikaciju.

## Testiranje

Testovi pokrivaju svih 8 domenskih klasa i sve sistemske operacije, kao i tok metode `izvrsi()` u klasi `ApstraktnaSO`. Pristup bazi se u testovima sistemskih operacija zamenjuje EasyMock mock objektom.

```
mvn test
```

## JSON

Dodate su sistemske operacije za izvoz časova u JSON fajl (`EksportujCasoveUJsonSO`) i uvoz časova iz JSON fajla (`UveziCasoveIzJsonSO`). Dostupne su iz menija **JSON** u serverskoj formi.

## Dokumentacija

JavaDoc je napisan za domenske klase i sistemske operacije. Generiše se iz Eclipse-a (Project → Generate Javadoc) i nije deo repozitorijuma.

## Git

Rad je organizovan po GitHub Flow strategiji: `main` je stabilna grana, a svaka celina rada ima svoju granu (`mvn-migracija`, `testiranje`, `dokumentovanje`, `json_api`, `validacija`). Grane se ne brišu, a milestone-ovi su označeni tagovima:

| Tag | Opis |
|-----|------|
| 1.0 | Maven migracija, aplikacija funkcionalna |
| 1.1 | Testirana verzija |
| 1.2 | Dokumentovana i testirana verzija |
| 1.3 | JSON integracija |
