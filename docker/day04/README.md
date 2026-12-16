# MongoDB + Mongo Express w Dockerze

Projekt przedstawia uruchomienie oraz konfigurację dokumentowej bazy danych **MongoDB** wraz z webowym panelem administracyjnym **Mongo Express** w izolowanym środowisku kontenerowym **Docker**.

---

## Architektura rozwiązania

Środowisko składa się z dwóch współpracujących kontenerów działających we wspólnej sieci dev-net typu `bridge` w Dockerze:

```text
+-------------------------------------------------------------------+
|                        Host (Ubuntu 22.04.05)                     |
|                                                                   |
|   Przeglądarka WWW (http://localhost:8086)                        |
|          |                                                        |
|          v  Mapowanie portów (8086:8081)                          |
|  +-------------------------------------------------------------+  |
|  |                 Sieć Dockera (Bridge Network)               |  |
|  |                 Wbudowany DNS: 127.0.0.11                   |  |
|  |                                                             |  |
|  |  +-----------------------+       +-----------------------+  |  |
|  |  |    mongo-express      |       |       mongodb         |  |  |
|  |  |  (Panel WWW / Admin)  | ----> |   (Baza danych NoSQL) |  |  |
|  |  |      Port: 8081       |  TCP  |      Port: 27017      |  |  |
|  |  +-----------------------+ 27017 +-----------------------+  |  |
|  |                                              |              |  |
|  +----------------------------------------------|--------------+  |
|                                                 v                 |
|                                        [ Docker Volume  ]         |
|                                        (/data/db - dev-data)      |
+-------------------------------------------------------------------+
```

### Komponenty i przepływ danych

1. **MongoDB (`mongodb`)**
   * **Rola:** Główna dokumentowa baza danych NoSQL przechowująca kolekcje w formacie BSON/JSON.
   * **Komunikacja:** Nasłuchuje na wewnętrznym porcie `27017` w sieci Dockera.
   * **Trwałość danych (Persistence):** Dane zapisywane są w wolumenie dev-data zamontowanym pod `/data/db`, co zabezpiecza bazę przed utratą danych po restarcie lub usunięciu kontenera.

2. **Mongo Express (`mongo-express`)**
   * **Rola:** Interfejs webowy ułatwiający zarządzanie bazami, kolekcjami oraz dodawanie i edycję dokumentów JSON z poziomu przeglądarki.
   * **Dostęp z zewnątrz:** Port `8081` kontenera jest zmapowany na port `8086` maszyny hosta (`http://localhost:8086`).
   * **Rozwiązywanie nazw (DNS):** Kontener łączy się z bazą po nazwie hosta `mongodb` na porcie `27017` dzięki wbudowanemu w Dockera serwerowi DNS (`127.0.0.11`).

---

## Wymagania wstępne

* zainstalowany **Docker Engine** oraz **Docker Compose**,
* wolny port `8086` na hoście (oraz `27017`, jeśli port bazy jest udostępniany na zewnątrz).

---

## Struktura katalogu

```text
day04/
├── compose.yml          # Definicja kontenerów, sieci oraz wolumenów
├── .env                 # Zmienne środowiskowe (dane logowania do bazy i panelu)
└── README.md            # Dokumentacja projektu i architektury
-- .gitignore            # Pliki, ktore sa do zignorowania na repo
-- .env.example          # Przykadowy plik z danymi
```

---

## Uruchomienie i zarządzanie

### 1. Uruchomienie usług w tle
```bash
docker compose up -d
```

### 2. Sprawdzenie stanu kontenerów
```bash
docker compose ps
```

### 3. Podgląd logów
```bash
# Logi obu usług na żywo
docker compose logs -f

# Logi wybranej usługi
docker compose logs -f mongodb
docker compose logs -f mongo-express
```

### 4. Zatrzymanie środowiska
```bash
# Zatrzymanie i usunięcie kontenerów (z zachowaniem danych w wolumenie)
docker compose down

# Zatrzymanie wraz z usunięciem wolumenów (UWAGA: usuwa dane z bazy)
docker compose down -v
```

---

## Dostęp i diagnostyka

* **Panel administracyjny Mongo Express:** `http://localhost:8086`
* **Test rozwiązywania nazw DNS wewnątrz sieci Dockera:**
  ```bash
  docker exec mongo-express nslookup mongodb
  ```
* **Połączenie z powłoką bazy danych (`mongosh`):**
  ```bash
  docker exec -it mongodb mongosh -u <MONGO_USER> -p <MONGO_PASS>
  ```
