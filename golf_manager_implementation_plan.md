# Golf Manager – Vollständiger Implementierungsplan

> **Ziel:** Ein rundenbasiertes Golfmanager-Spiel (Singleplayer, offline) mit Spring Boot 4 Backend (Maven, PostgreSQL in Docker) und einer reinen Vanilla-JS / HTML5 / CSS3 Oberfläche. 500 simulierte Golfer, Weltrangliste, Turniersystem, Sponsoren, Ausrüstung, Training.

---

## Inhaltsverzeichnis

1. [Projektstruktur](#1-projektstruktur)
2. [Datenbankschema](#2-datenbankschema)
3. [Domain-Modell (Java)](#3-domain-modell-java)
4. [Backend-Services](#4-backend-services)
5. [REST-API-Endpunkte](#5-rest-api-endpunkte)
6. [Spielmechaniken im Detail](#6-spielmechaniken-im-detail)
7. [Frontend-Architektur](#7-frontend-architektur)
8. [Frontend-Module im Detail](#8-frontend-module-im-detail)
9. [Turnier-Engine](#9-turnier-engine)
10. [Weltrangliste](#10-weltrangliste)
11. [Sponsoren-System](#11-sponsoren-system)
12. [Ausrüstungs-System](#12-ausrüstungs-system)
13. [Trainings-System](#13-trainings-system)
14. [KI-Simulation (499 Golfer)](#14-ki-simulation-499-golfer)
15. [Tageswechsel-Pipeline](#15-tageswechsel-pipeline)
16. [Datenpersistenz & Spielstand](#16-datenpersistenz--spielstand)
17. [Docker & Infrastruktur](#17-docker--infrastruktur)
18. [Implementierungs-Sessions (Phasenplan)](#18-implementierungs-sessions-phasenplan)
19. [Technische Detailentscheidungen](#19-technische-detailentscheidungen)

---

## 1. Projektstruktur

```
golf-manager/
├── backend/
│   ├── pom.xml
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/golfmanager/
│   │   │   │   ├── GolfManagerApplication.java
│   │   │   │   ├── config/
│   │   │   │   │   ├── DatabaseConfig.java
│   │   │   │   │   └── WebConfig.java          (CORS)
│   │   │   │   ├── domain/
│   │   │   │   │   ├── model/                  (JPA Entities)
│   │   │   │   │   └── enums/
│   │   │   │   ├── repository/                 (Spring Data JPA)
│   │   │   │   ├── service/
│   │   │   │   │   ├── game/
│   │   │   │   │   ├── tournament/
│   │   │   │   │   ├── simulation/
│   │   │   │   │   └── ai/
│   │   │   │   ├── controller/                 (REST)
│   │   │   │   └── dto/
│   │   │   └── resources/
│   │   │       ├── application.yml
│   │   │       └── db/migration/               (Flyway SQL)
│   │   └── test/
├── frontend/
│   ├── index.html
│   ├── css/
│   │   ├── reset.css
│   │   ├── layout.css
│   │   ├── components.css
│   │   └── tournament.css
│   └── js/
│       ├── main.js                 (App-Init, Router)
│       ├── api.js                  (fetch-Wrapper)
│       ├── state.js                (zentraler App-State)
│       ├── views/
│       │   ├── dashboard.js
│       │   ├── training.js
│       │   ├── equipment.js
│       │   ├── sponsors.js
│       │   ├── tournament-list.js
│       │   ├── tournament-play.js  (Live-Ticker)
│       │   ├── rankings.js
│       │   └── profile.js
│       └── components/
│           ├── attr-bar.js         (Attribut-Balken)
│           ├── leaderboard.js
│           ├── day-advance.js      (Nächster-Tag-Button)
│           └── toast.js
├── docker-compose.yml
└── README.md
```

---

## 2. Datenbankschema

### 2.1 Tabellen-Übersicht

```sql
-- Spielstand / Meta
game_state           -- Singleton-Zeile: aktuelles Datum, Spieler-ID
golfers              -- 500 Golfer (Spieler + KI)
golfer_attributes    -- Attributwerte (1:1 zu golfers)
golfer_equipment     -- M:N-Relation Golfer <-> Equipment
equipment            -- Ausrüstungsgegenstände-Katalog
sponsors             -- Sponsor-Katalog
golfer_sponsors      -- aktive Sponsorverträge
tournaments          -- Turnierkalender (eine Saison = 40–50 Turniere)
tournament_categories-- Kategoriedefinitionen (Major, WGC, Stroke Play, ...)
tournament_rounds    -- 4 Runden pro Turnier (R1..R4)
tournament_entries   -- Welcher Golfer hat sich angemeldet / ist dabei
tournament_scores    -- Score pro Golfer pro Runde (total + per hole)
hole_results         -- Einzelne Loch-Ergebnisse (Schlag-für-Schlag)
world_ranking        -- Snapshot der Weltrangliste (wird wöchentlich neu geschrieben)
ranking_points       -- Punkte pro Turnier und Platz
training_log         -- Protokoll der täglichen Trainingspunkte-Verteilung
```

### 2.2 Detailschema

```sql
-- ============================================================
-- GAME STATE
-- ============================================================
CREATE TABLE game_state (
    id              BIGSERIAL PRIMARY KEY,
    current_date    DATE NOT NULL DEFAULT '2024-01-01',
    player_golfer_id BIGINT NOT NULL,
    season          INT NOT NULL DEFAULT 2024,
    created_at      TIMESTAMP DEFAULT NOW()
);

-- ============================================================
-- GOLFER
-- ============================================================
CREATE TABLE golfers (
    id              BIGSERIAL PRIMARY KEY,
    first_name      VARCHAR(50) NOT NULL,
    last_name       VARCHAR(50) NOT NULL,
    nationality     VARCHAR(3) NOT NULL,       -- ISO 3166-1 alpha-3
    age             INT NOT NULL,
    is_player       BOOLEAN NOT NULL DEFAULT FALSE,
    money           DECIMAL(12,2) NOT NULL DEFAULT 5000.00,
    training_points_per_day INT NOT NULL DEFAULT 10,
    created_at      TIMESTAMP DEFAULT NOW()
);

-- ============================================================
-- ATTRIBUTE
-- ============================================================
CREATE TABLE golfer_attributes (
    id              BIGSERIAL PRIMARY KEY,
    golfer_id       BIGINT NOT NULL REFERENCES golfers(id),
    -- Schlag-Qualitäten
    driving         INT NOT NULL DEFAULT 400 CHECK (driving BETWEEN 0 AND 1000),
    fairway_shot    INT NOT NULL DEFAULT 400 CHECK (fairway_shot BETWEEN 0 AND 1000),
    bunker_shot     INT NOT NULL DEFAULT 300 CHECK (bunker_shot BETWEEN 0 AND 1000),
    putting         INT NOT NULL DEFAULT 400 CHECK (putting BETWEEN 0 AND 1000),
    rough_shot      INT NOT NULL DEFAULT 350 CHECK (rough_shot BETWEEN 0 AND 1000),
    chip            INT NOT NULL DEFAULT 350 CHECK (chip BETWEEN 0 AND 1000),
    -- Persönliche Eigenschaften
    power           INT NOT NULL DEFAULT 400 CHECK (power BETWEEN 0 AND 1000),
    stamina         INT NOT NULL DEFAULT 400 CHECK (stamina BETWEEN 0 AND 1000),
    mental_strength INT NOT NULL DEFAULT 400 CHECK (mental_strength BETWEEN 0 AND 1000),
    concentration   INT NOT NULL DEFAULT 400 CHECK (concentration BETWEEN 0 AND 1000),
    wind_reading    INT NOT NULL DEFAULT 300 CHECK (wind_reading BETWEEN 0 AND 1000),
    green_reading   INT NOT NULL DEFAULT 350 CHECK (green_reading BETWEEN 0 AND 1000)
);
CREATE UNIQUE INDEX idx_golfer_attributes ON golfer_attributes(golfer_id);

-- ============================================================
-- AUSRÜSTUNG
-- ============================================================
CREATE TABLE equipment (
    id              BIGSERIAL PRIMARY KEY,
    name            VARCHAR(100) NOT NULL,
    category        VARCHAR(30) NOT NULL,   -- GLOVES, SHOES, CLUB_DRIVER, CLUB_IRON,
                                             -- CLUB_PUTTER, CLUB_WEDGE, BAG, SHIRT, CAP
    tier            INT NOT NULL DEFAULT 1,  -- 1=Basic, 2=Standard, 3=Pro, 4=Elite
    price           DECIMAL(10,2) NOT NULL,
    -- Boni als JSON: {"driving": 20, "power": 10} etc.
    bonuses         JSONB NOT NULL DEFAULT '{}',
    description     VARCHAR(500)
);

CREATE TABLE golfer_equipment (
    golfer_id       BIGINT NOT NULL REFERENCES golfers(id),
    equipment_id    BIGINT NOT NULL REFERENCES equipment(id),
    purchased_at    DATE NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    PRIMARY KEY (golfer_id, equipment_id)
);

-- ============================================================
-- SPONSOREN
-- ============================================================
CREATE TABLE sponsors (
    id              BIGSERIAL PRIMARY KEY,
    name            VARCHAR(100) NOT NULL,
    category        VARCHAR(20) NOT NULL,     -- MAIN, SECONDARY, HEADWEAR
    max_slots       INT NOT NULL DEFAULT 1,   -- wie viele Golfer gleichzeitig
    weekly_payment  DECIMAL(10,2) NOT NULL,
    -- Anforderungen als JSON
    requirements    JSONB NOT NULL DEFAULT '{}',
    -- z.B. {"min_ranking": 50, "min_wins_last_year": 1, "min_tournaments": 5}
    tier            INT NOT NULL DEFAULT 1
);

CREATE TABLE golfer_sponsors (
    id              BIGSERIAL PRIMARY KEY,
    golfer_id       BIGINT NOT NULL REFERENCES golfers(id),
    sponsor_id      BIGINT NOT NULL REFERENCES sponsors(id),
    slot_type       VARCHAR(20) NOT NULL,     -- MAIN, SECONDARY_1, SECONDARY_2, HEADWEAR
    contract_start  DATE NOT NULL,
    contract_end    DATE NOT NULL,
    weekly_payment  DECIMAL(10,2) NOT NULL,
    active          BOOLEAN NOT NULL DEFAULT TRUE
);

-- ============================================================
-- TURNIERKATEGORIEN
-- ============================================================
CREATE TABLE tournament_categories (
    id              BIGSERIAL PRIMARY KEY,
    name            VARCHAR(100) NOT NULL,    -- "Major", "WGC", "Stroke Play 500", ...
    ranking_multiplier DECIMAL(4,2) NOT NULL DEFAULT 1.0,
    prize_money_base DECIMAL(12,2) NOT NULL,
    qualification_type VARCHAR(20) NOT NULL,  -- OPEN, RANKING, QUALIFICATION_EVENT
    qualification_threshold INT,             -- Weltranglistenplatz (z.B. top 50)
    cut_after_round INT NOT NULL DEFAULT 2,  -- nach Runde 2
    cut_top_n       INT NOT NULL DEFAULT 65, -- Top 65 + Ties kommen durch
    color_hex       VARCHAR(7) DEFAULT '#4CAF50'
);

-- ============================================================
-- TURNIERE
-- ============================================================
CREATE TABLE tournaments (
    id              BIGSERIAL PRIMARY KEY,
    name            VARCHAR(150) NOT NULL,
    category_id     BIGINT NOT NULL REFERENCES tournament_categories(id),
    season          INT NOT NULL,
    start_date      DATE NOT NULL,           -- Donnerstag
    end_date        DATE NOT NULL,           -- Sonntag
    location        VARCHAR(150) NOT NULL,
    country         VARCHAR(3) NOT NULL,
    course_name     VARCHAR(100) NOT NULL,
    -- Platzdaten
    total_par       INT NOT NULL DEFAULT 72,
    total_yards     INT NOT NULL DEFAULT 7200,
    -- Loch-Konfiguration als JSON Array [{"hole": 1, "par": 4, "yards": 420}, ...]
    course_layout   JSONB NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'SCHEDULED',
                    -- SCHEDULED, REGISTRATION_OPEN, IN_PROGRESS, COMPLETED
    winner_golfer_id BIGINT REFERENCES golfers(id),
    prize_money_total DECIMAL(12,2)
);

-- ============================================================
-- ANMELDUNGEN
-- ============================================================
CREATE TABLE tournament_entries (
    id              BIGSERIAL PRIMARY KEY,
    tournament_id   BIGINT NOT NULL REFERENCES tournaments(id),
    golfer_id       BIGINT NOT NULL REFERENCES golfers(id),
    entry_date      DATE NOT NULL,
    made_cut        BOOLEAN,                 -- NULL = noch nicht gespielt
    final_position  INT,
    prize_money_won DECIMAL(10,2) DEFAULT 0,
    ranking_points_won INT DEFAULT 0,
    UNIQUE(tournament_id, golfer_id)
);

-- ============================================================
-- RUNDEN
-- ============================================================
CREATE TABLE tournament_rounds (
    id              BIGSERIAL PRIMARY KEY,
    tournament_id   BIGINT NOT NULL REFERENCES tournaments(id),
    golfer_id       BIGINT NOT NULL REFERENCES golfers(id),
    round_number    INT NOT NULL CHECK (round_number BETWEEN 1 AND 4),
    round_date      DATE NOT NULL,
    total_strokes   INT,
    total_to_par    INT,
    status          VARCHAR(20) NOT NULL DEFAULT 'PENDING',
                    -- PENDING, COMPLETED, WITHDRAWN
    UNIQUE(tournament_id, golfer_id, round_number)
);

-- ============================================================
-- LOCH-ERGEBNISSE
-- ============================================================
CREATE TABLE hole_results (
    id              BIGSERIAL PRIMARY KEY,
    round_id        BIGINT NOT NULL REFERENCES tournament_rounds(id),
    hole_number     INT NOT NULL CHECK (hole_number BETWEEN 1 AND 18),
    par             INT NOT NULL,
    yards           INT NOT NULL,
    strokes         INT NOT NULL,
    score_label     VARCHAR(20) NOT NULL,  -- EAGLE, BIRDIE, PAR, BOGEY, etc.
    -- Schlag-für-Schlag als JSON Array
    shots           JSONB NOT NULL,
    -- z.B. [{"number": 1, "club": "DRIVER", "yards": 291, "result": "FAIRWAY", "remaining": 96},
    --        {"number": 2, "club": "9_IRON", "yards": 96, "result": "GREEN", "remaining_ft": 15, "remaining_in": 3},
    --        {"number": 3, "club": "PUTTER", "yards_ft": 15, "result": "NEAR_HOLE", "remaining_in": 4},
    --        {"number": 4, "club": "PUTTER", "yards_in": 4, "result": "HOLED"}]
    UNIQUE(round_id, hole_number)
);

-- ============================================================
-- WELTRANGLISTE
-- ============================================================
CREATE TABLE world_ranking (
    id              BIGSERIAL PRIMARY KEY,
    snapshot_date   DATE NOT NULL,
    golfer_id       BIGINT NOT NULL REFERENCES golfers(id),
    rank_position   INT NOT NULL,
    total_points    DECIMAL(10,4) NOT NULL,
    tournaments_played INT NOT NULL DEFAULT 0,
    wins_this_year  INT NOT NULL DEFAULT 0,
    UNIQUE(snapshot_date, golfer_id)
);

-- ============================================================
-- RANGLISTENPUNKTE-TABELLE
-- ============================================================
CREATE TABLE ranking_points (
    id              BIGSERIAL PRIMARY KEY,
    category_id     BIGINT NOT NULL REFERENCES tournament_categories(id),
    finish_position INT NOT NULL,
    points          INT NOT NULL,
    UNIQUE(category_id, finish_position)
);

-- ============================================================
-- TRAINING LOG
-- ============================================================
CREATE TABLE training_log (
    id              BIGSERIAL PRIMARY KEY,
    golfer_id       BIGINT NOT NULL REFERENCES golfers(id),
    log_date        DATE NOT NULL,
    -- Zugeteilte Trainingspunkte pro Attribut
    driving_tp      INT NOT NULL DEFAULT 0,
    fairway_tp      INT NOT NULL DEFAULT 0,
    bunker_tp       INT NOT NULL DEFAULT 0,
    putting_tp      INT NOT NULL DEFAULT 0,
    rough_tp        INT NOT NULL DEFAULT 0,
    chip_tp         INT NOT NULL DEFAULT 0,
    power_tp        INT NOT NULL DEFAULT 0,
    stamina_tp      INT NOT NULL DEFAULT 0,
    mental_tp       INT NOT NULL DEFAULT 0,
    concentration_tp INT NOT NULL DEFAULT 0,
    wind_tp         INT NOT NULL DEFAULT 0,
    green_tp        INT NOT NULL DEFAULT 0
);
```

---

## 3. Domain-Modell (Java)

### 3.1 Enums

```
com.golfmanager.domain.enums/
├── AttributeType.java          -- DRIVING, FAIRWAY_SHOT, BUNKER_SHOT, PUTTING,
│                                  ROUGH_SHOT, CHIP, POWER, STAMINA,
│                                  MENTAL_STRENGTH, CONCENTRATION,
│                                  WIND_READING, GREEN_READING
├── EquipmentCategory.java      -- GLOVES, SHOES, CLUB_DRIVER, CLUB_IRON,
│                                  CLUB_PUTTER, CLUB_WEDGE, BAG, SHIRT, CAP
├── SponsorSlotType.java        -- MAIN, SECONDARY_1, SECONDARY_2, HEADWEAR
├── TournamentStatus.java       -- SCHEDULED, REGISTRATION_OPEN, IN_PROGRESS, COMPLETED
├── QualificationType.java      -- OPEN, RANKING, QUALIFICATION_EVENT
├── ShotResult.java             -- TEE_BOX, FAIRWAY, ROUGH, BUNKER, GREEN,
│                                  NEAR_HOLE, HOLED, WATER, OOB
├── Club.java                   -- DRIVER, 3_WOOD, 5_WOOD, 3_HYBRID, 4_IRON ... 9_IRON,
│                                  PW, GW, SW, LW, PUTTER
├── ScoreLabel.java             -- DOUBLE_EAGLE, EAGLE, BIRDIE, PAR, BOGEY,
│                                  DOUBLE_BOGEY, TRIPLE_PLUS
└── RoundStatus.java            -- PENDING, COMPLETED, WITHDRAWN
```

### 3.2 JPA Entities (Kurzübersicht)

Jede Tabelle aus Abschnitt 2 erhält eine entsprechende Entity-Klasse mit:
- `@Entity`, `@Table`, Lombok `@Data`/`@Builder`
- `@Id @GeneratedValue(strategy = IDENTITY)`
- Alle Felder mit entsprechenden JPA-Annotationen
- JSON-Felder mit `@Type(JsonType.class)` (Hibernate Types)
- Sinnvolle `@ManyToOne`, `@OneToMany`, `@ManyToMany` Relationen

**Wichtig:** `GolferAttributes` enthält eine Hilfsmethode:
```java
public int getEffectiveAttribute(AttributeType type) {
    // Basis-Wert + alle aktiven Equipment-Boni
}
```

---

## 4. Backend-Services

### 4.1 Service-Übersicht

```
service/
├── game/
│   ├── GameStateService.java       -- Spielstand laden/speichern, aktuelles Datum
│   ├── DayAdvanceService.java      -- Orchestriert den Tageswechsel (zentrale Pipeline)
│   └── InitializationService.java  -- Spielstart: 500 Golfer generieren, Saison anlegen
├── golfer/
│   ├── GolferService.java          -- CRUD Golfer, Attribute lesen
│   ├── TrainingService.java        -- Trainingspunkte verteilen und anwenden
│   └── EquipmentService.java       -- Kauf, Ausrüsten, Boni-Berechnung
├── sponsor/
│   └── SponsorService.java         -- Verträge abschließen, wöchentliche Zahlungen
├── tournament/
│   ├── TournamentService.java      -- Turnierkalender, Anmeldung, Status
│   ├── TournamentEngine.java       -- Vollständige Berechnung eines Turniers
│   ├── RoundSimulator.java         -- Simuliert eine Runde für einen Golfer
│   ├── HoleSimulator.java          -- Simuliert ein einzelnes Loch (Schlag für Schlag)
│   ├── CutCalculator.java          -- Cut-Berechnung nach Runde 2
│   └── PrizeDistributor.java       -- Preisgeldverteilung + Ranglistenpunkte
├── ranking/
│   └── WorldRankingService.java    -- Berechnung und Snapshot der Weltrangliste
└── ai/
    └── AiGolferStrategy.java       -- KI-Trainingsentscheidungen für 499 Golfer
```

### 4.2 DayAdvanceService (Kernstück)

```java
@Service
@Transactional
public class DayAdvanceService {

    public DayAdvanceResult advanceDay() {
        LocalDate today = gameStateService.getCurrentDate();
        LocalDate tomorrow = today.plusDays(1);

        // 1. Training anwenden (alle 500 Golfer)
        trainingService.applyDailyTraining(today);

        // 2. KI-Golfer: neue Trainingsziele setzen
        aiGolferStrategy.planTraining(tomorrow);

        // 3. Turniertage berechnen
        //    - Wenn heute Donnerstag: Runde 1 aller aktiven Turniere berechnen
        //    - Freitag: Runde 2 + Cut
        //    - Samstag: Runde 3
        //    - Sonntag: Runde 4 + Preisgeld + Punkte
        tournamentDayProcessor.process(today);

        // 4. Wöchentliche Sponsorzahlungen (Montag)
        if (tomorrow.getDayOfWeek() == MONDAY) {
            sponsorService.processWeeklyPayments();
            worldRankingService.recalculate(tomorrow);
        }

        // 5. Datum vorrücken
        gameStateService.setCurrentDate(tomorrow);

        // 6. Spielstand speichern
        gameStateService.save();

        return new DayAdvanceResult(tomorrow, ...);
    }
}
```

---

## 5. REST-API-Endpunkte

### Basis-URL: `http://localhost:8080/api/v1`

```
GET    /game/state                    -- Aktuelles Datum, Spieler-ID, Geld
POST   /game/advance-day              -- Tageswechsel auslösen
POST   /game/new                      -- Neues Spiel starten (500 Golfer generieren)

GET    /player                        -- Spieler-Golfer mit Attributen + Equipment
GET    /player/attributes             -- Nur Attribute (inkl. Equipment-Boni)
PUT    /player/training               -- Trainingspunkte-Verteilung einstellen
                                         Body: {"driving": 3, "putting": 4, ...}
GET    /player/training/current       -- Aktuelle Trainingszuteilung

GET    /equipment/shop                -- Alle kaufbaren Items
POST   /equipment/buy/{id}            -- Item kaufen
PUT    /equipment/{id}/activate       -- Item anlegen/ablegen

GET    /sponsors/available            -- Sponsoren, die Spieler qualifiziert für
GET    /sponsors/active               -- Aktive Verträge des Spielers
POST   /sponsors/sign/{id}/{slot}     -- Vertrag abschließen
DELETE /sponsors/cancel/{contractId}  -- Vertrag kündigen

GET    /tournaments                   -- Alle Turniere der Saison (mit Status)
GET    /tournaments/{id}              -- Turnierdetails inkl. Platz
POST   /tournaments/{id}/register     -- Spieler anmelden
GET    /tournaments/{id}/leaderboard  -- Aktueller Spielstand (alle Runden)
GET    /tournaments/{id}/full-result  -- Vollständiges Ergebnis nach Berechnung
                                         inkl. Schlag-für-Schlag (nur Spieler)

GET    /ranking/world                 -- Aktuelle Weltrangliste (top 200)
GET    /ranking/world/full            -- Komplette Rangliste (500 Golfer)

GET    /golfers/{id}                  -- Einzelner Golfer (öffentliches Profil)
GET    /golfers                       -- Alle 500 Golfer (Übersicht)
```

### Response-DTOs (Auswahl)

```java
// GameStateDTO
record GameStateDTO(
    long playerId, String playerName, LocalDate currentDate,
    String dayOfWeek, BigDecimal playerMoney, int weekNumber, int season
) {}

// PlayerAttributeDTO
record PlayerAttributeDTO(
    int driving, int fairwayShot, int bunkerShot, int putting,
    int roughShot, int chip, int power, int stamina,
    int mentalStrength, int concentration, int windReading, int greenReading,
    Map<String, Integer> equipmentBonuses,    // Attribut -> Bonus
    Map<String, Integer> effectiveAttributes  // Endwerte
) {}

// TournamentResultDTO (wird an Frontend geschickt, wenn Turnier fertig berechnet)
record TournamentResultDTO(
    long tournamentId, String name, List<RoundResultDTO> playerRounds,
    List<LeaderboardEntryDTO> finalLeaderboard, int playerFinishPosition,
    BigDecimal prizeMoneyWon, int rankingPointsWon
) {}

// HoleResultDTO
record HoleResultDTO(
    int holeNumber, int par, int yards,
    int strokes, String scoreLabel, List<ShotDTO> shots
) {}

// ShotDTO
record ShotDTO(
    int number, String club, Integer distanceYards,
    Integer distanceFt, Integer distanceIn,
    String result, String description
) {}
```

---

## 6. Spielmechaniken im Detail

### 6.1 Attribut-System

**12 Attribute**, je 0–1000 Punkte:

| Kategorie | Attribut | Einfluss auf |
|-----------|----------|--------------|
| Schlag | `driving` | Treffsicherheit Abschlag (Fairway vs. Rough/Bunker) |
| Schlag | `fairwayShot` | Präzision vom Fairway auf das Grün |
| Schlag | `bunkerShot` | Aus Bunker: Distanzkontrolle, Richtung |
| Schlag | `putting` | Anzahl Putts, Einlochwahrscheinlichkeit |
| Schlag | `roughShot` | Aus dem Rough: Distanzverlust, Kontrolle |
| Schlag | `chip` | Chip-Präzision aus <50 yd |
| Persönlich | `power` | Schlagdistanz (Drive-Länge) |
| Persönlich | `stamina` | Leistungsabfall ab Runde 3/4 |
| Persönlich | `mentalStrength` | Verhalten unter Druck, bei Bogey-Serien |
| Persönlich | `concentration` | Varianz-Reduktion (weniger "Ausreißer") |
| Persönlich | `windReading` | Windkompensation (weniger Schläge bei Wind) |
| Persönlich | `greenReading` | Putt-Linienlesen (1-Putt-Wahrscheinlichkeit ↑) |

**Effektiver Wert** = Basis-Attribut + Summe aller aktiven Equipment-Boni (Cap: 1000).

### 6.2 Score-Berechnung pro Loch

Die `HoleSimulator`-Klasse berechnet jeden Schlag deterministisch mit einem Seed (TournamentID + GolferID + Round + Hole), sodass dasselbe Ergebnis immer reproduzierbar ist.

**Algorithmus:**

```
1. Abschlag (Par 4/5) oder Tee Shot (Par 3):
   - Drive-Distanz = power * 0.35 + driving * 0.05 + Random(-20..+20)
   - Landing: P(Fairway) = driving / 1000 * 0.85 (bei 1000 = 85% Fairway)
   - Wenn Rough: Distanzmalus für nächsten Schlag
   - Wenn Bunker: Bunkermalus

2. Annäherungsschlag (wenn noch nicht auf Grün):
   - Je nach Distanz: fairwayShot / roughShot / bunkerShot / chip
   - Ergebnis: Abstand zum Loch in Fuß

3. Putt(s):
   - 1. Putt: Abstand → Anzahl weiterer Putts
   - greenReading senkt Wahrscheinlichkeit für 3-Putt

4. Gesamt-Schläge → Score-Label bestimmen
```

**Distanz-Formel für Drive:**
```
baseDistance = 220 + (power / 1000) * 120  →  220 bis 340 yd
variation    = gaussian(0, (1000 - concentration) / 50)
finalDistance = baseDistance + variation
```

**Fairway-Trefferquote:**
```
P(Fairway) = 0.40 + (driving / 1000) * 0.45
           = 0.40 (bei 0) bis 0.85 (bei 1000)
```

**Ermüdungseffekt (`stamina`):**
```
fatigueMultiplier = 1.0 - max(0, (currentHole - 10) / 80) * (1 - stamina/1000)
// Ab Loch 10 sinkt Leistung leicht, weniger bei hoher Ausdauer
// Wird ab Runde 3 und 4 additiv verschlechtert
```

**Druck-Effekt (`mentalStrength`):**
```
// Wenn letzten 3 Löcher ≥ 3 Bogeys → pressure = true
if pressure:
    varianceMultiplier *= 1.0 + (1 - mentalStrength/1000) * 0.3
```

### 6.3 Score-Label-Grenzen

| Strokes vs Par | Label |
|----------------|-------|
| -3 oder besser | DOUBLE_EAGLE / ALBATROSS |
| -2 | EAGLE |
| -1 | BIRDIE |
| 0 | PAR |
| +1 | BOGEY |
| +2 | DOUBLE_BOGEY |
| +3 oder mehr | TRIPLE_PLUS |

---

## 7. Frontend-Architektur

### 7.1 Grundprinzipien

- **Kein Framework** – reines Vanilla JS (ES6 Module `type="module"`)
- **Single Page Application** per Hash-Router (`#/dashboard`, `#/training`, etc.)
- **Zentraler State** in `state.js` (JavaScript-Objekt, kein Store-Framework)
- **API-Schicht** in `api.js` – alle fetch()-Calls gebündelt
- **Event-Bus** für komponentenübergreifende Kommunikation (simples Publish/Subscribe)
- **CSS Custom Properties** für ein konsistentes Design-System

### 7.2 Farbschema und Design

```css
:root {
    --color-bg:          #0f1a0f;   /* Sehr dunkles Grün */
    --color-bg-card:     #1a2e1a;   /* Karten-Hintergrund */
    --color-bg-input:    #243324;   /* Input-Felder */
    --color-primary:     #4caf50;   /* Golf-Grün */
    --color-primary-dim: #2e7d32;
    --color-accent:      #ffd700;   /* Gold für Siege/Majors */
    --color-text:        #e8f5e9;
    --color-text-dim:    #81c784;
    --color-danger:      #f44336;
    --color-success:     #66bb6a;
    --font-main:         'Courier New', monospace;  /* Scoreboard-Feeling */
    --font-ui:           'Segoe UI', sans-serif;
}
```

### 7.3 Layout

```
┌─────────────────────────────────────────────────────┐
│  HEADER: Golf Manager | Datum | Wochentag | 💰 Geld │
├──────────┬──────────────────────────────────────────┤
│          │                                          │
│ SIDEBAR  │           MAIN CONTENT                   │
│          │                                          │
│ - Dashboard     (je nach #/route)                   │
│ - Training                                          │
│ - Equipment                                         │
│ - Sponsoren                                         │
│ - Turniere                                          │
│ - Rangliste                                         │
│          │                                          │
├──────────┴──────────────────────────────────────────┤
│  FOOTER: [Nächster Tag ▶] | Weltranglistenplatz     │
└─────────────────────────────────────────────────────┘
```

Der **"Nächster Tag"-Button** ist immer sichtbar im Footer.

---

## 8. Frontend-Module im Detail

### 8.1 `main.js` – Router

```javascript
// Hash-Router
const routes = {
    '#/dashboard':     views.dashboard,
    '#/training':      views.training,
    '#/equipment':     views.equipment,
    '#/sponsors':      views.sponsors,
    '#/tournaments':   views.tournamentList,
    '#/tournament/:id':views.tournamentPlay,
    '#/ranking':       views.rankings,
    '#/profile':       views.profile,
};

window.addEventListener('hashchange', renderRoute);
window.addEventListener('load', async () => {
    await initApp();   // Spielstand laden
    renderRoute();
});
```

### 8.2 `views/dashboard.js`

Zeigt:
- Spielerattribute als animierte Fortschrittsbalken (12 Balken)
- Nächste Turniere (3 Karten)
- Aktuelle Weltrangposition
- Letztes Turnierergebnis
- Geld / Equipment-Übersicht

### 8.3 `views/training.js`

**Interaktive Trainingspunkte-Verteilung:**

```
Verfügbare TP: 10  Verbleibend: 3

Driving          [====|=======     ] 540
  Training:  ─  +2  +
  Kosten: 1 TP/Punkt

Putting          [========|====    ] 820
  Training:  ─  +1  +
  Kosten: 2 TP/Punkt  (diminshing returns!)

[Übernehmen]  [Zurücksetzen]
```

Die +/- Buttons sind direkt. Kosten werden live berechnet und angezeigt. Das Formular sendet `PUT /player/training` wenn der Nutzer auf „Übernehmen" klickt.

### 8.4 `views/equipment.js`

Zwei Tabs: **Mein Equipment** | **Shop**

Im Shop: Gefiltert nach Kategorie (Dropdown), sortiert nach Preis. Jedes Item zeigt Name, Tier (★ Sterne), Preis, Boni-Liste. Kaufen-Button deaktiviert, wenn zu wenig Geld.

### 8.5 `views/sponsors.js`

Vier Sponsor-Slots sichtbar:
```
[HAUPTSPONSOR]     [NEBEN 1]     [NEBEN 2]     [KOPF]
  Frei               Frei          Frei          Frei
  [Vertrag +]        [Vertrag +]   ...
```

Darunter: Liste verfügbarer Sponsoren mit Anforderungen. Nicht erfüllte Anforderungen rot markiert.

### 8.6 `views/tournament-list.js`

Kalender-ähnliche Darstellung. Für jedes Turnier:
- Name, Kategorie (farbig), Datum, Ort
- Status: GEPLANT / ANMELDUNG / LÄUFT / ABGESCHLOSSEN
- Eigene Position (wenn abgeschlossen)
- Button: [Anmelden] / [Abmelden] / [Ergebnis anzeigen]

### 8.7 `views/tournament-play.js` – Live-Ticker ⭐

Dies ist die komplexeste View. Ablauf:

```
1. GET /tournaments/{id}/full-result  →  komplettes Turnierergebnis laden
2. Leaderboard-Sidebar aufbauen
3. Spieler-Runden sequentiell abspielen (ein Loch nach dem anderen)

Für jedes Loch:
  - Loch-Header anzeigen: "Loch 5 • Par 4 • 412 yd"
  - Schlag 1 anzeigen, 1 Sekunde warten
  - Schlag 2 anzeigen, 2 Sekunden warten
  - Schlag 3 anzeigen, 3 Sekunden warten
  - ...
  - Score-Label einblenden (z.B. "BIRDIE 🐦 -1")
  - Leaderboard aktualisieren
  - Nächstes Loch

Am Ende der Runde: Zusammenfassung
Nach Runde 2: Cut-Nachricht (Spieler schafft Cut? Ja/Nein)
Nach Runde 4: Endergebnis, Preisgeld, Ranglistenpunkte
```

**Technische Umsetzung des Tickers:**

```javascript
async function playHole(holeResult) {
    showHoleHeader(holeResult);
    for (let i = 0; i < holeResult.shots.length; i++) {
        await sleep((i + 1) * 1000);   // 1s, 2s, 3s, ...
        appendShot(holeResult.shots[i]);
    }
    await sleep(800);
    showScoreLabel(holeResult);
    updateLeaderboard();
}

async function sleep(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}
```

**Schuss-Darstellung (Beispiel):**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Loch 2  •  Par 4  •  387 yd
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. Driver    ▶  291 yd  →  Fairway  (96 yd zum Loch)
  2. 9-Eisen   ▶  96 yd   →  Grün     (22 ft 3" zum Loch)
  3. Putter    ▶  22 ft   →  nahe Loch (5")
  4. Putter    ▶  5"      →  ⛳ Eingelocht!

                           PAR  (E)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 9. Turnier-Engine

### 9.1 Turnierformat

- **Donnerstag:** Runde 1 (18 Löcher, alle angemeldeten Spieler)
- **Freitag:** Runde 2 (18 Löcher) → danach Cut
- **Samstag:** Runde 3 (Top 65 + Ties)
- **Sonntag:** Runde 4 → Sieger, Preisgeld, Punkte

### 9.2 Platzkonfiguration (18 Löcher)

Jeder Kurs hat eine `courseLayout` JSON-Konfiguration:

```json
[
  {"hole": 1,  "par": 4, "yards": 420, "difficulty": 8},
  {"hole": 2,  "par": 4, "yards": 387, "difficulty": 5},
  {"hole": 3,  "par": 3, "yards": 175, "difficulty": 3},
  {"hole": 4,  "par": 5, "yards": 545, "difficulty": 6},
  ...
]
```

`difficulty` (1–18) beeinflusst leicht die Varianz der Simulation.

### 9.3 Cut-Berechnung

```java
public CutResult calculateCut(List<TwoRoundScore> scores) {
    scores.sort(Comparator.comparing(TwoRoundScore::totalStrokes));
    int cutPosition = Math.min(65, scores.size());
    int cutScore = scores.get(cutPosition - 1).totalStrokes();
    // Ties: alle mit cutScore kommen durch
    int cutScoreWithTies = cutScore;
    return new CutResult(cutScoreWithTies, ...);
}
```

### 9.4 Preisgeldverteilung

```java
// Beispiel für ein 2.000.000€-Turnier
private static final double[] PRIZE_PERCENTAGES = {
    0.18, 0.108, 0.068, 0.048, 0.040, // 1.-5.
    0.036, 0.0335, 0.031, 0.029, 0.027, // 6.-10.
    // ... bis Platz 65
};
```

### 9.5 Ranglistenpunkte

```java
// Definiert in ranking_points-Tabelle
// Beispiel Major:
// 1. Platz: 100 Punkte
// 2. Platz:  60 Punkte
// 3. Platz:  38 Punkte
// ...
// 65. Platz:  2 Punkte
```

### 9.6 Qualifikationskriterien

```java
public boolean isQualified(Golfer golfer, Tournament tournament) {
    return switch (tournament.getCategory().getQualificationType()) {
        case OPEN -> true;
        case RANKING -> {
            int rank = worldRankingService.getCurrentRank(golfer.getId());
            yield rank <= tournament.getCategory().getQualificationThreshold();
        }
        case QUALIFICATION_EVENT -> qualTournamentService
            .hasQualified(golfer.getId(), tournament);
    };
}
```

---

## 10. Weltrangliste

### 10.1 Berechnungsformel

Die Weltrangliste wird jeden **Montag** neu berechnet.

```
Punkte-Divisor = max(tournamentCount, minDivisor)
  minDivisor = 13 (Mindest-Divisor, damit man genug Turniere spielt)

Gesamtpunkte = Summe(Ranking-Punkte aus allen Turnieren letzter 2 Jahre)
             / max(13, Anzahl_gespielte_Turniere_letzte_2_Jahre)

Weltranglistenposition = Sortierung nach Gesamtpunkten (absteigend)
```

### 10.2 WorldRankingService

```java
@Service
public class WorldRankingService {

    @Transactional
    public void recalculate(LocalDate date) {
        LocalDate twoYearsAgo = date.minusYears(2);

        List<GolferRankingData> data = rankingRepository
            .findRankingDataForAllGolfers(twoYearsAgo, date);

        data.forEach(d -> {
            int divisor = Math.max(13, d.tournamentsPlayed());
            double points = d.totalPoints() / divisor;
            d.setCalculatedPoints(points);
        });

        data.sort(Comparator.comparingDouble(GolferRankingData::calculatedPoints).reversed());

        // Snapshot in world_ranking schreiben
        saveSnapshot(date, data);
    }
}
```

---

## 11. Sponsoren-System

### 11.1 Sponsor-Slots

Jeder Golfer hat **4 Slots**:
- **1× Hauptsponsor** (MAIN) – höchste wöchentliche Zahlung
- **2× Nebensponsor** (SECONDARY_1, SECONDARY_2)
- **1× Kopfbedeckung** (HEADWEAR)

### 11.2 Sponsor-Anforderungen (Beispiele)

```json
// Anfänger-Sponsor (Tier 1) – keine Anforderungen
{"requirements": {}}

// Mid-Tier Sponsor
{"requirements": {"min_ranking": 200, "min_tournaments_year": 5}}

// Premium Hauptsponsor
{"requirements": {"min_ranking": 50, "min_wins_last_year": 1}}

// Elite Kopfbedeckungssponsor
{"requirements": {"min_ranking": 20, "min_majors_participated": 2}}
```

### 11.3 Wöchentliche Zahlungen

Jeden Montag: `SponsorService.processWeeklyPayments()` iteriert alle aktiven Verträge und addiert `weeklyPayment` zum Golfer-Konto.

Vertragsende: automatisch wenn `contract_end < currentDate`. Dann Slot wieder frei.

### 11.4 Sponsor-Katalog (Mindestinhalt)

| Tier | Typ | Name | Wöchentlich | Anforderung |
|------|-----|------|-------------|-------------|
| 1 | MAIN | LocalSports GmbH | 500€ | keine |
| 1 | SECONDARY | SportsShop24 | 200€ | keine |
| 1 | HEADWEAR | CapWorld | 150€ | keine |
| 2 | MAIN | RegionalBank AG | 1.500€ | Top 300 |
| 2 | SECONDARY | FitnessPro | 600€ | Top 300 |
| 3 | MAIN | NationalSport Corp | 4.000€ | Top 100 |
| 3 | SECONDARY | SportsDrink Co. | 1.500€ | Top 150 |
| 4 | MAIN | GolfElite Brand | 12.000€ | Top 30, 1 Sieg |
| 4 | HEADWEAR | LuxuryCaps | 3.000€ | Top 50 |

---

## 12. Ausrüstungs-System

### 12.1 Equipment-Kategorien und Boni

Jedes Item hat eine `bonuses`-JSON, die prozentuale oder absolute Boni auf Attribute gibt. Im Code werden sie als absolute Punkte addiert.

**Beispiel-Katalog:**

```
GLOVES (Handschuhe):
  Tier 1 – Basic Gloves (50€):   {"fairway_shot": +10, "chip": +10}
  Tier 2 – Pro Grip (150€):      {"fairway_shot": +25, "chip": +20, "bunker_shot": +15}
  Tier 3 – Tour Gloves (400€):   {"fairway_shot": +45, "chip": +35, "bunker_shot": +30}

SHOES (Schuhe):
  Tier 1 – Basic Shoes (80€):    {"driving": +10, "power": +5}
  Tier 2 – Golf Pro (250€):      {"driving": +25, "power": +15, "stamina": +10}
  Tier 3 – Tour Cleats (700€):   {"driving": +50, "power": +30, "stamina": +25}

CLUB_DRIVER (Driver):
  Tier 1 – Old Driver (0€, Startausrüstung): {}
  Tier 2 – Standard Driver (500€):  {"driving": +30, "power": +20}
  Tier 3 – Pro Driver (1500€):      {"driving": +65, "power": +45}
  Tier 4 – Elite Driver (5000€):    {"driving": +120, "power": +80}

CLUB_PUTTER:
  Tier 1 – Basic Putter (0€):     {}
  Tier 2 – Mallet Putter (400€):  {"putting": +35, "green_reading": +20}
  Tier 3 – Tour Putter (1200€):   {"putting": +70, "green_reading": +45}
  Tier 4 – Blade Pro (4000€):     {"putting": +120, "green_reading": +80}

CLUB_IRON:
  Tier 1 – Basic Irons (0€):      {}
  Tier 2 – Game Improve (800€):   {"fairway_shot": +40, "rough_shot": +20}
  Tier 3 – Players Irons (2500€): {"fairway_shot": +85, "rough_shot": +45}
  Tier 4 – Forged Blades (8000€): {"fairway_shot": +150, "rough_shot": +80, "concentration": +30}

BAG:
  Tier 2 – Pro Bag (300€):        {"concentration": +15, "mental_strength": +10}

CAP (andere als Sponsor):
  Tier 1 – Basic Cap (30€):       {"concentration": +5}
```

### 12.2 Startausrüstung

Der Spieler startet mit:
- Old Driver (kostenlos, keine Boni)
- Basic Irons (kostenlos, keine Boni)
- Basic Putter (kostenlos, keine Boni)
- 5.000€ Startkapital

### 12.3 Ein Equipment-Slot pro Kategorie

Jeder Golfer kann pro Kategorie **nur 1 aktives Item** haben. Beim Aktivieren eines neuen Items wird das alte automatisch deaktiviert (aber nicht verkauft – bleibt im Besitz).

---

## 13. Trainings-System

### 13.1 Tägliche Trainingspunkte

Der Spieler hat **10 Trainingspunkte pro Tag** (Basiswert). Diese können auf die 12 Attribute verteilt werden.

Nicht ausgegebene Punkte verfallen – kein Sparen möglich.

### 13.2 Diminishing Returns

```java
public int trainingPointsRequired(int currentValue, int targetValue) {
    int totalCost = 0;
    for (int v = currentValue; v < targetValue; v++) {
        totalCost += costPerPoint(v);
    }
    return totalCost;
}

private int costPerPoint(int currentValue) {
    if (currentValue < 690) return 1;
    if (currentValue < 850) return 2;
    if (currentValue < 930) return 4;
    if (currentValue < 970) return 8;
    if (currentValue < 990) return 16;
    if (currentValue < 1000) return 32;
    return Integer.MAX_VALUE; // bereits auf Maximum
}
```

### 13.3 Tägliches Training anwenden

```java
public void applyDailyTraining(Golfer golfer, TrainingAllocation allocation) {
    GolferAttributes attr = golfer.getAttributes();
    for (AttributeType type : AttributeType.values()) {
        int assignedTP = allocation.get(type);
        if (assignedTP <= 0) continue;
        int current = attr.get(type);
        int pointsGained = calculateGain(current, assignedTP);
        attr.set(type, Math.min(1000, current + pointsGained));
    }
}

private int calculateGain(int currentValue, int trainingPoints) {
    int gained = 0;
    int remaining = trainingPoints;
    int v = currentValue;
    while (remaining > 0 && v < 1000) {
        int cost = costPerPoint(v);
        if (remaining >= cost) {
            remaining -= cost;
            gained++;
            v++;
        } else {
            break;
        }
    }
    return gained;
}
```

### 13.4 KI-Training

Die 499 KI-Golfer trainieren ebenfalls täglich. `AiGolferStrategy` entscheidet basierend auf:
- Aktuellem Attribut-Profil (schwächste Attribute priorisieren)
- Turnier-Kalender (vor Majors: mental/concentration pushen)
- Realistischer Variation (nicht alle KI-Golfer trainieren gleich)

---

## 14. KI-Simulation (499 Golfer)

### 14.1 Golfer-Generierung

`InitializationService.generate500Golfers()` erstellt beim Spielstart 499 KI-Golfer mit:
- Zufälligem Vor-/Nachnamen (aus Name-Listen nach Nationalität)
- Normalverteilten Attributen (Mean = 400, SD = 80) für Anfänger
- Einige Golfer starten mit höheren Werten (Topstars: Mean = 700, SD = 50)
- Zufälliges Startgeld (0€ bis 50.000€)
- Zufällige Starausrüstung (Tier 1-2)

**Verteilung der 499 Golfer:**
- 50 Golfer: „Elite" (Attribute 600–800)
- 150 Golfer: „Pro" (Attribute 400–600)
- 200 Golfer: „Durchschnitt" (Attribute 250–450)
- 99 Golfer: „Anfänger" (Attribute 100–300)

### 14.2 KI-Entscheidungen

Die KI trifft täglich folgende Entscheidungen (alles automatisch):
1. **Training:** TP auf schwächste Attribute verteilen
2. **Equipment:** Kaufen wenn genug Geld (Priorität: Driver, Putter, Irons)
3. **Sponsoren:** Besten verfügbaren Sponsor in freie Slots eintragen
4. **Turnier-Anmeldung:** Wenn qualifiziert und Timing passt

### 14.3 Turnier-Simulation für KI

Die `TournamentEngine` berechnet alle Runden für alle Spieler. KI-Golfer laufen durch denselben `HoleSimulator` wie der menschliche Spieler – kein Unterschied in der Berechnung. Nur die Darstellung (Live-Ticker) ist exklusiv für den Spieler.

---

## 15. Tageswechsel-Pipeline

Wenn der Spieler auf **"Nächster Tag"** klickt, läuft folgende Sequenz im Backend:

```
POST /api/v1/game/advance-day

Pipeline (alles in einer Transaktion oder sequentiell):

1. TRAINING ANWENDEN
   └── Für alle 500 Golfer: dailyTraining() mit ihrer aktuellen Allocation
   └── KI: AiGolferStrategy.generateAllocation() für jeden KI-Golfer

2. TURNIERBERECHNUNG (abhängig vom Wochentag)
   Donnerstag → Runde 1 aller startenden Turniere berechnen
   Freitag    → Runde 2 + Cut berechnen
   Samstag    → Runde 3
   Sonntag    → Runde 4 + Preisgeld + Punkte + Sieger eintragen

3. WOCHENSTART (nur Montag)
   └── Weltrangliste neu berechnen
   └── Sponsorzahlungen an alle (500 Golfer)
   └── Neue Turnier-Anmeldungen für KI-Golfer öffnen

4. DATUM VORRÜCKEN
   └── currentDate + 1 Tag

5. SPIELSTAND SPEICHERN
   └── Alle Änderungen an DB committen

6. RESPONSE
   └── DayAdvanceResult zurückgeben:
       - Neues Datum
       - Was ist heute passiert (Zusammenfassung)
       - Alle Turnierergebnisse des Tages
       - Neue Weltranglistenposition (falls Montag)
       - Sponsor-Zahlung (falls Montag)
```

---

## 16. Datenpersistenz & Spielstand

- Spielstand wird **bei jedem Tageswechsel** automatisch gespeichert (kein manuelles Speichern nötig)
- PostgreSQL ist die einzige Datenquelle – kein separates Save-File
- **Flyway** für Datenbankmigrationen
- Spring Boot Actuator für Health-Checks

**Neue Spielrunde starten:**
`POST /api/v1/game/new` löscht alle Daten und initialisiert neu.

---

## 17. Docker & Infrastruktur

### 17.1 `docker-compose.yml`

```yaml
version: '3.9'
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: golfmanager
      POSTGRES_USER: golf
      POSTGRES_PASSWORD: golf123
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  backend:
    build: ./backend
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/golfmanager
      SPRING_DATASOURCE_USERNAME: golf
      SPRING_DATASOURCE_PASSWORD: golf123
    depends_on:
      - postgres

volumes:
  pgdata:
```

### 17.2 `pom.xml` – Abhängigkeiten

```xml
<dependencies>
  <!-- Spring Boot Starters -->
  <dependency>spring-boot-starter-web</dependency>
  <dependency>spring-boot-starter-data-jpa</dependency>
  <dependency>spring-boot-starter-validation</dependency>
  <dependency>spring-boot-starter-actuator</dependency>

  <!-- Database -->
  <dependency>postgresql</dependency>
  <dependency>flyway-core</dependency>

  <!-- JSON für JSONB-Felder -->
  <dependency>hypersistence-utils-hibernate-63</dependency>

  <!-- Lombok -->
  <dependency>lombok</dependency>

  <!-- Test -->
  <dependency>spring-boot-starter-test</dependency>
</dependencies>
```

### 17.3 `application.yml`

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/golfmanager
    username: golf
    password: golf123
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
  flyway:
    enabled: true
    locations: classpath:db/migration

server:
  port: 8080

golf-manager:
  simulation:
    seed-base: 42          # Basis-Seed für reproduzierbare Simulation
  game:
    golfer-count: 500
    training-points-per-day: 10
    player-start-money: 5000.00
```

---

## 18. Implementierungs-Sessions (Phasenplan)

### Phase 1 – Projekt-Setup & Datenbankfundament (Session 1)

**Ziel:** Lauffähige Basis mit DB-Schema

1. Maven-Projekt mit Spring Boot 4 erstellen
2. `docker-compose.yml` schreiben
3. Flyway-Migrations-SQLs für alle Tabellen schreiben
4. Alle JPA-Entities erstellen (Domain-Modell)
5. Alle Enums erstellen
6. Alle Repositories (Spring Data JPA)
7. `README.md` mit Setup-Anleitung
8. Basis `application.yml`
9. CORS-Config (`WebConfig.java`)

**Test:** Anwendung startet, Tabellen werden angelegt.

---

### Phase 2 – Golfer-Generierung & Spielstart (Session 2)

**Ziel:** 500 Golfer erzeugen, Spielstart-Logik

1. `InitializationService`: 500 Golfer generieren mit realistischen Attributen
2. Namenslisten (CSV/JSON) für ~20 Nationalitäten
3. Startausrüstung + Startgeld zuweisen
4. Turnier-Kalender für eine Saison generieren (40 Turniere)
5. Kurs-Layouts generieren (40 verschiedene Kurse)
6. Initiale Weltrangliste aufbauen
7. Sponsoren-Katalog initialisieren (Data-SQL)
8. Equipment-Katalog initialisieren (Data-SQL)
9. `POST /game/new` Endpunkt

**Test:** Neues Spiel erstellt 500 Golfer, 40 Turniere, Rangliste.

---

### Phase 3 – Spieler-Kernfunktionen (Session 3)

**Ziel:** Spieler kann seinen Golfer verwalten

1. `GolferService` + `GET /player`
2. `TrainingService` + `PUT /player/training` + `GET /player/training/current`
3. `EquipmentService` + Kauf/Aktivierung
4. `SponsorService` + Vertragsabschluss
5. `GET /game/state`
6. Alle zugehörigen DTOs
7. Unit-Tests für TrainingService (Diminishing Returns)
8. Unit-Tests für EquipmentService (Bonus-Berechnung)

---

### Phase 4 – Turnier-Engine (Session 4)

**Ziel:** Einzelnes Turnier vollständig berechnen

1. `HoleSimulator`: Schlag-für-Schlag-Simulation (deterministisch, Seed-basiert)
2. `RoundSimulator`: 18 Löcher für einen Golfer
3. `CutCalculator`: Cut nach Runde 2
4. `TournamentEngine`: Orchestrierung für alle Teilnehmer
5. `PrizeDistributor`: Preisgeld + Ranglistenpunkte
6. `TournamentService` + Endpunkte
7. Unit-Tests für HoleSimulator (Schlag-Logik)
8. Integrations-Test: Ein Turnier vollständig durchrechnen

---

### Phase 5 – Tageswechsel & KI (Session 5)

**Ziel:** "Nächster Tag" funktioniert für alle 500 Golfer

1. `DayAdvanceService`: Orchestriert die komplette Pipeline
2. `AiGolferStrategy`: KI-Training und KI-Entscheidungen
3. `WorldRankingService`: Wöchentliche Neuberechnung
4. `SponsorService.processWeeklyPayments()`
5. `POST /game/advance-day` Endpunkt
6. Spielstand-Speicherung testen
7. Performance-Test: Tageswechsel mit 500 Golfern < 3 Sekunden

---

### Phase 6 – Frontend Basis (Session 6)

**Ziel:** HTML/CSS/JS-Grundgerüst, Router, API-Anbindung

1. `index.html`: Layout mit Header, Sidebar, Main, Footer
2. `css/reset.css`, `css/layout.css`
3. `js/api.js`: fetch-Wrapper für alle Endpunkte
4. `js/state.js`: Zentraler App-State
5. `js/main.js`: Hash-Router
6. `views/dashboard.js`: Übersicht-View
7. `components/day-advance.js`: "Nächster Tag"-Button
8. `components/attr-bar.js`: Attribut-Fortschrittsbalken
9. `components/toast.js`: Benachrichtigungen

---

### Phase 7 – Frontend Management-Views (Session 7)

**Ziel:** Training, Equipment, Sponsoren vollständig im Frontend

1. `views/training.js`: Interaktive TP-Verteilung mit Diminishing-Returns-Anzeige
2. `css/components.css`: Buttons, Karten, Tabs, Formulare
3. `views/equipment.js`: Shop + Inventar-View
4. `views/sponsors.js`: Sponsor-Slots + Vertragsabschluss
5. `views/profile.js`: Spieler-Profil, Karriere-Statistiken
6. Responsive Design (Sidebar collapsible auf kleinen Screens)

---

### Phase 8 – Frontend Turnier-Views (Session 8)

**Ziel:** Turnier-Übersicht und der Live-Ticker

1. `views/tournament-list.js`: Kalender-View, Anmeldung
2. `css/tournament.css`: Turnier-spezifische Stile
3. `views/tournament-play.js`: **Live-Ticker** mit Schritt-für-Schritt-Animation
4. `components/leaderboard.js`: Live-Leaderboard-Komponente
5. `views/rankings.js`: Weltranglisten-View

---

### Phase 9 – Polish & Tests (Session 9)

**Ziel:** Alles funktioniert, fehlerfrei

1. Vollständiger End-to-End-Test: Neues Spiel → 4 Wochen vorrücken → Turnier spielen
2. Edge Cases: Spieler schafft Cut nicht, Spieler gewinnt Turnier
3. Performance-Optimierung: N+1-Queries eliminieren, Indizes prüfen
4. Fehlerbehandlung Frontend: Netzwerk-Fehler, leere States
5. `README.md` vervollständigen: Setup, Start, Spielanleitung
6. Browser-Konsole: keine JS-Fehler
7. Finale Code-Bereinigung

---

## 19. Technische Detailentscheidungen

### 19.1 Simulation-Seed

Jedes Loch-Ergebnis ist **deterministisch reproduzierbar**:

```java
long seed = tournamentId * 1_000_000L
          + golferId * 10_000L
          + roundNumber * 100L
          + holeNumber;
Random rng = new Random(seed);
```

So kann das Frontend das Ergebnis jederzeit neu abrufen und bekommt dasselbe Ergebnis.

### 19.2 Transaktionen

`DayAdvanceService.advanceDay()` läuft in einer einzigen `@Transactional`-Methode. Bei Fehler: Rollback, kein halbfertiger Tageswechsel.

### 19.3 Berechnungs-Timing

Das Backend berechnet das Turnier **komplett vor** und gibt das Ergebnis zurück. Der Live-Ticker im Frontend ist **rein visuell** – die Daten sind schon da. Das verhindert, dass ein langsamer Client das Spiel bremst.

### 19.4 Frontend State-Management

```javascript
// state.js – zentrales Singleton
export const state = {
    gameDate: null,
    playerGolfer: null,
    playerMoney: 0,
    worldRank: null,
    currentTournament: null,
    trainingAllocation: {},
    listeners: new Map(),

    set(key, value) {
        this[key] = value;
        this.notify(key, value);
    },
    on(key, callback) { /* ... */ },
    notify(key, value) { /* ... */ }
};
```

### 19.5 Turnier-Wochenstruktur

```
Mo  Di  Mi  Do  Fr  Sa  So
                R1  R2  R3  R4   ← Turnier A
        R1  R2  R3  R4            ← Turnier B (nächste Woche)
```

In einer Saison kann es pro Woche bis zu 2 simultane Turniere geben (wie in der Realität). Der Spieler kann sich nur für eines gleichzeitig anmelden.

### 19.6 API-Error-Handling

Alle Fehler folgen diesem Format:
```json
{
    "error": "INSUFFICIENT_FUNDS",
    "message": "Nicht genug Geld für diesen Kauf.",
    "details": {"required": 500.00, "available": 120.50}
}
```

Das Frontend zeigt Fehler als Toast-Benachrichtigungen an.

### 19.7 Datums-Konzept

- Saison 2024: Januar bis Dezember 2024
- Turniere: Frühling bis Herbst (ca. März–Oktober), einige Winter-Events
- Winterpause: Dezember–Februar (nur Training, keine Turniere)
- Spielstart: 1. Januar der aktuellen Saison

---

*Ende des Implementierungsplans. Insgesamt ~9 Coding-Sessions à 2–4 Stunden. Gesamtumfang: ca. 8.000–12.000 Zeilen Code (Backend + Frontend).*
