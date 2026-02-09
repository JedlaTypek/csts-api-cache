# 🏆 Dance Competition API Proxy

Tento projekt slouží jako cache vrstva a veřejná replika CSTS API. Cílem je stahovat data jednou za čas (pomocí n8n), ukládat je v původní podobě do PostgreSQL a nabízet je vývojářům skrze rychlé FastAPI bez omezení (rate limitingu) původního zdroje.

## 🏗 Architektura
- **PostgreSQL**: Ukládá kompletní JSON objekty (JSONB) pro 1:1 replikaci.
- **FastAPI**: Poskytuje identické endpointy jako původní API, ale čte data z lokální DB.
- **Docker Network (`dance-net`)**: Slouží k propojení s externím n8n, které běží v jiné složce/projektu.

## 📂 Adresářová struktura
```text
.
├── docker-compose.yml    # Orchestrace Postgres + FastAPI
├── .env                  # DB přihlašovací údaje (nastav si své!)
└── api/
    ├── Dockerfile        # Instrukce pro sestavení API
    ├── main.py           # Aplikační logika FastAPI
    ├── database.py       # Připojení k DB
    └── requirements.txt  # Závislosti
```

Tady máš kompletní projekt zabalený do jednoho Markdown bloku. Stačí si obsah jednotlivých sekcí zkopírovat do příslušných souborů ve tvém serverovém adresáři.
Markdown

## 📖 API Dokumentace (Replikace)
Na původním api funguje filtrování podle datumu, ale nefunguje filtrování podle výkonnostní třídy a kategorie. API tyto filtrační požadavky ignoruje. Níže jsou příklady funkčních dotazů a struktura dat.

### Endpoint: Seznam akcí

`GET /api/1/events?filter=date>=2026-02-09 AND date<=2026-05-09 Odpověď:`
```JSON
{
"collection": [
    {
      "id": 1213,
      "dateFrom": "2026-02-14",
      "dateTo": "2026-02-14",
      "eventCompetitions": [
        {
          "id": 1207,
          "state": 3,
          "dayOfEvent": 1,
          "name": "Říčanský pohár 2026 - Sobota",
          "city": "Říčany",
          "street": "Škroupova 2025",
          "zipCode": "25101",
          "addressNote": "Sportovní hala",
          "organizer": "Fuego Říčany zs.",
          "responsiblePerson": "Mgr. Jan Beránek",
          "promoter": "Fuego Říčany zs.",
          "phone": "603559476",
          "email": "beranek.jan@centrum.cz",
          "music": "Fuego Djs",
          "danceFloor": "15x24 (eventuelně 2 parkety 15x12)",
          "prizes": "Pro první 3 páry v každé kategorii - diplom, květina, pohár/medaile.",
          "costs": "Pouze odborným pracovníkům a faukcnionářům dle FŘ ČSTS.",
          "entranceFee": "Děti (8-15), senioři, ZTP - 50 Kč, Dospělí - 250 Kč, Vstupné na Galavečer 400 Kč - místenkové ke stolům.",
          "note": "Chrániče na podpatky povinné !!\nSemifinále a finále taneční ligy Senioři-I-STT a Senioři-I-LAT a finále taneční ligy Senioři-II-STT a Senioři-II-LAT proběhne ve večerním Galavečeru od 19:00 hod. Veškeré bližší info na www.ricanskypohar.cz\n\n",
          "registrationDeadline": "2026-02-11T21:59:59+01:00",
          "excuseDeadline": "2026-02-14T23:59:59+01:00",
          "registrationTimesDeadline": "2026-02-13T05:00:00+01:00",
          "resultsUploadDeadline": "2026-02-15T23:59:59+01:00",
          "competitionCancelDeadline": "2026-02-10T23:59:59+01:00",
          "hallOpening": "07:00",
          "competitionsStart": "07:50",
          "juryMeeting": "2026-02-14T06:15:00+00:00",
          "createdDate": "2024-11-05T13:13:08.5475226+01:00",
          "updateDate": "2025-12-31T12:40:46.9106633+01:00",
          "publishingDate": "2025-12-31T12:40:46.9106633+01:00",
          "dateApproved": true,
          "privateInCalendar": false,
          "referenceNumber": 6600022624,
          "registrationFee": 15600.00,
          "date": "2026-02-14T00:00:00"
        }
      ],
      "foreignCompetitionEvents": []
    },
    ...
]
}
```

### Endpoint: Sportovní kategorie

`GET /api/1/events/1213/competitions?filter=eventCompetitionId=1207`

```JSON
{
  "collection": [
    {
      "id": 35997,
      "eventId": 1213,
      "eventCompId": 1207,
      "dayOfEvent": 1,
      "fromClassId": 2,
      "ageId": 8,
      "competitorId": 1,
      "disciplineId": 1,
      "seriesId": 3,
      "typeId": 2,
      "checkinEnd": "07:45",
      "startFee": 200,
      "dances": [
        "Waltz",
        "Viennese Waltz",
        "Quickstep"
      ],
      "date": "2026-02-14T00:00:00"
    },
    ...
  ]
}
```

### Příklad nefunkčního dotazu
`https://www.csts.cz/api/1/events?filter=date>=2026-02-09 AND date<=2026-05-09 AND class=2 AND age=10`

Systém vyfiltruje podle data ale ostatní filtry ignoruje. Tohle se snažím opravit.

V tomto filtrování je nutné ještě implementovat:
- Věková kategorie
- Výkonnostní třída
- Disciplína (Standartní, Latinskoamerické, ...)
- Seriál (VS, TPV, ...)

Případně ještě:
- Typ soutěže
- Oblast/divize

### Dokumentace hodnot
#### Věková kategorie
| ID | Kategorie |
| :--- | :--- |
| 1 | Do-8-let |
| 2 | Děti-1 |
| 3 | Děti-2 |
| 4 | Děti |
| 5 | Junioři-1 |
| 6 | Junioři-2 |
| 7 | Junioři |
| 8 | Mládež |
| 9 | Do-21-let |
| 10 | Dospělí |
| 11 | Senioři-1 |
| 12 | Senioři-2 |
| 13 | Senioři-3 |
| 14 | Senioři-4 |
| 15 | Senioři-5 |
| 16 | Senioři |

#### Výkonnostní třída
| ID | Třída |
| :--- | :--- |
| 1 | Entry |
| 2 | E |
| 3 | D |
| 4 | C |
| 5 | B |
| 6 | A |
| 7 | M |
| 8 | Open |
| 9 | Novice |
| 10 | Bronze |
| 11 | Silver |
| 12 | Gold |

#### Seriál
| ID | Seriál |
| :--- | :--- |
| 1 | Výkonnostní sport |
| 2 | Tanec pro všechny |
| 3 | Profesionálové |
| 4 | Karibské tance |

#### Disciplína
| ID | Disciplína |
| :--- | :--- |
| 1 | STT (Standardní tance) |
| 2 | LAT (Latinskoamerické tance) |
| 3 | Kombinace |
| 4 | Breaking |
| 5 | Jeden tanec |
| 6 | FreeStyle |
| 7 | Showdance STT |
| 8 | Showdance LAT |
| 9 | 10 tanců |
| 10 | Bachata |
| 11 | Merengue |
| 12 | Salsa |
| 13 | Showdance Bachata |
| 14 | Showdance Merengue |
| 15 | Showdance Salsa |
| 16 | Karibik |
| 17 | Ostatní |

#### Typ soutěží
| ID | Typ soutěže |
| :--- | :--- |
| 1 | Postupová |
| 2 | Pohárová |
| 3 | Taneční liga |
| 4 | Super taneční liga |
| 5 | Mistrovství České republiky |
| 6 | Vrcholová |
| 7 | G-Cup |

#### Oblast/divize
| ID | Oblast |
| :--- | :--- |
| 1 | Pražská divize |
| 2 | Středočeská divize |
| 3 | Jihočeská divize |
| 4 | Plzeňská divize |
| 5 | Karlovarská divize |
| 6 | Ústecká divize |
| 7 | Liberecká divize |
| 8 | Královéhradecká divize |
| 9 | Pardubická divize |
| 10 | Vysočina divize |
| 11 | Jihomoravská divize |
| 12 | Olomoucká divize |
| 13 | Moravsko-slezská divize |
| 14 | Zlínská divize |

## 🤖 n8n Workflow & Distribuce

Data v databázi slouží jako "single source of truth". n8n je využívá pro plánované souhrny a interaktivního bota.

### 1. Úkol: Pravidelné týdenní souhrny
Místo notifikace při každé změně posílá systém ucelený přehled.
- **Trigger:** `Schedule Node` (každé pondělí 08:00).
- **Logika:** Dotaz do Postgresu na okno `CURRENT_DATE` až `CURRENT_DATE + 7 days`.
- **Formát:** Použití uzlu `Summarize` pro seskupení soutěží podle dnů. Na Discord odchází jeden přehledný Embed s kompletním programem na týden.

### 2. Úkol: Měsíční kalendář (Výhled)
- **Trigger:** `Schedule Node` (1. den v měsíci).
- **Logika:** Výběr všech eventů na následujících 30 dní.
- **Cíl:** Poskytnout tanečníkům možnost plánovat výjezdy s dostatečným předstihem.

### 3. Úkol: Interaktivní Discord Bot (Filtrování)
Zatím implementováno jako deterministický bot reagující na parametry v příkazu.
- **Trigger:** `Discord Trigger` (Message Created).
- **Příkazy:** Např. `!souteze [kategorie] [trida]`.
- **Zpracování:** n8n v uzlu `Code` rozparsuje zprávu, převede text na příslušná ID (např. "profi" -> `fromClassId: 8`) a provede SQL dotaz.
- **Odpověď:** Bot vypíše nalezené shody nebo zahlásí, že pro daný filtr nic nenašel.

## 🚀 Budoucí vylepšení (Backlog)
- **AI Agent Integration:** Nahrazení pevných příkazů bota za `AI Agent Node` s `Postgres Tool`. Umožní to dotazy přirozenou řečí (např. "Najdi mi latinu v Praze příští měsíc").
- **Personalizované notifikace:** Možnost pro uživatele "odebírat" konkrétní věkové kategorie (n8n by sledovalo jejich preference v samostatné tabulce).