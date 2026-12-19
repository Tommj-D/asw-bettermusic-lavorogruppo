# BetterMusic con Docker

Questo documento è la **guida operativa per eseguire BetterMusic in container** tramite Docker Compose (`docker-compose.yml`), senza dover installare Java o Gradle sulla macchina host.

### Rapporto con il `README.md`
- **[README.md](README.md)** è il documento principale del progetto: descrive il dominio applicativo, gli endpoint REST, le scelte progettuali (eventi Kafka, copie locali su PostgreSQL, cancellazione delle recensioni) e la sequenza completa di avvio e test sia con Docker Compose sia in locale sull'host.
- **`DOCKER.md`** (questa guida) approfondisce esclusivamente l'ambiente containerizzato: spiega come è composto lo stack Docker, le scelte di isolamento/sicurezza e i comandi dedicati ai container.

---

## Cosa viene avviato

Il file [docker-compose.yml](docker-compose.yml) avvia **8 servizi e 9 container**, includendo **2 istanze** di `recensioni-seguite`:

| Servizio | Container | Ruolo | Porta interna | Accesso dall'host |
|---|---|---|---|---|
| `api-gateway` | 1 | Punto di ingresso unico per le richieste HTTP verso i microservizi | 8080 | `http://127.0.0.1:8080` |
| `album` | 1 | Gestisce gli album su `album_db` e pubblica eventi su Kafka | 8080 | Tramite API Gateway |
| `recensioni` | 1 | Gestisce le recensioni su `recensioni_db`, mantiene una copia locale degli album e pubblica eventi di creazione/cancellazione | 8080 | Tramite API Gateway |
| `connessioni` | 1 | Gestisce le connessioni su `connessioni_db` e pubblica eventi di creazione/cancellazione | 8080 | Tramite API Gateway |
| `recensioni-seguite` | **2 repliche** | Aggiorna la propria copia locale (`recensioni_seguite_db`) dagli eventi Kafka e risponde senza chiamate REST sincrone | 8080 | Tramite API Gateway (bilanciato) |
| `consul` | 1 | Service discovery e controllo dello stato di salute dei servizi | 8500 | Solo reti interne Docker |
| `kafka` | 1 | Broker messaggi per gli eventi di dominio | 9092 | Solo reti interne Docker |
| `postgres` | 1 | Database PostgreSQL con 4 basi di dati separate (una per microservizio) | 5432 | Solo reti interne Docker |

* I moduli `*-api` sono librerie condivise incluse nei JAR dei microservizi durante la compilazione e non richiedono container separati.
* L'applicazione espone solo API REST (non è prevista una pagina web su `http://127.0.0.1:8080/`).

---

## Prerequisiti

* **Docker** avviato e **Docker Compose** con supporto alle opzioni `--wait` e `--wait-timeout`:
  * **Linux / WSL2:** Docker Engine + plugin Compose oppure Docker Desktop con integrazione WSL2 attiva.
  * **macOS e Windows:** Docker Desktop avviato in modalità **Linux containers**.
* **Connessione Internet** al primo avvio per scaricare le immagini base e le dipendenze Gradle.
* **`curl` e `jq`** installati per eseguire gli script di popolamento e verifica.
* **Memoria:** i limiti configurati per i 9 container sommano circa 6 GiB (oltre alla memoria usata temporaneamente da Gradle durante la build).

Tutti i comandi seguenti vanno eseguiti dalla **cartella principale del repository**.

---

## Guida passo-passo: avvio, verifica e arresto

### Passo 1 – Impostare la password di PostgreSQL e avviare lo stack

La variabile `POSTGRES_PASSWORD` è obbligatoria e non è salvata nel repository.

**Su Linux, WSL2 e macOS:**
```bash
export POSTGRES_PASSWORD=postgres
bash ./start-docker.sh
```
*(Se `POSTGRES_PASSWORD` non viene esportata prima, lo script la chiede in modo interattivo senza mostrarla a schermo; in quel caso però non resta salvata nel terminale per eventuali comandi `docker compose` successivi).*

**Su Windows (PowerShell):**
Avviare Docker Desktop (Linux containers) ed eseguire nella cartella del progetto:
```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\start-docker.ps1
```

Lo script compila le 5 immagini Java, avvia tutti i container e attende fino a 300 secondi che diventino `healthy`, stampando infine `BetterMusic disponibile su http://127.0.0.1:8080`. I database partono vuoti.

---

### Passo 2 – Verificare che container e API Gateway siano attivi

```bash
docker compose ps
curl --fail localhost:8080/actuator/health
```
* **Risultato atteso:** tutti e 9 i container in stato `Up (healthy)` e risposta `{"status":"UP"}` dal Gateway.

---

### Passo 3 – Verificare su Consul le 2 repliche di `recensioni-seguite`

```bash
docker compose exec consul curl -s localhost:8500/v1/health/service/recensioni-seguite?passing | jq 'length'
```
* **Risultato atteso:** `2` (entrambe le istanze sono registrate su Consul e superano gli healthcheck).

---

### Passo 4 – Eseguire il test minimale (popolamento e aggiornamenti)

Al primissimo avvio con volume Kafka vuoto, attendere 3 secondi dopo `./do-init-albums.sh` per dare tempo al broker di creare il topic e sincronizzare la copia locale in `recensioni`.

```bash
./do-init-albums.sh && sleep 3
./do-init-recensioni.sh && ./do-init-connessioni.sh && sleep 1
./run-sample-queries.sh | tail -n 15

./do-update-albums.sh && sleep 1
./run-sample-queries.sh | tail -n 15

./do-update-recensioni.sh && sleep 1
./run-sample-queries.sh | tail -n 15

./do-update-connessioni.sh && sleep 1
./run-sample-queries.sh | tail -n 15
```
- **Conteggi attesi per Alice, Bob e Carlo:** `5, 6, 5` → `5, 6, 5` → `6, 8, 7` → `7, 5, 8`.

---

### Passo 5 – Resettare i dati ed eseguire il test di cancellazione recensioni

Il test di cancellazione parte da database appena inizializzati. Per azzerare i volumi, riavviare lo stack, inizializzare il topic degli album e lanciare lo script di verifica:

```bash
export POSTGRES_PASSWORD=postgres
docker compose down -v && bash ./start-docker.sh
docker compose exec kafka kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --create --if-not-exists \
  --topic album-service-event-channel && sleep 2
./run-test-delete-recensioni.sh
```
- **Risultato atteso:**
  - recensioni totali rimaste nel sistema: da `6` a `4`;
  - recensioni seguite da **Alice, Bob e Carlo**: da `5, 6, 5` a `4, 4, 4` (vengono eliminate la recensione ID 2 e la recensione ID 6).

Per verificare anche la risposta HTTP su identificativo inesistente e l'indipendenza dalle chiamate REST:
```bash
curl -s -o /dev/null -w "%{http_code}\n" -X DELETE localhost:8080/recensioni/recensioni/999
docker compose stop album recensioni connessioni
curl -s localhost:8080/recensioni-seguite/recensioniseguite/Alice | jq length
docker compose start album recensioni connessioni
```
- **Risultato atteso:** `404` sul primo comando e `4` sul secondo.

---

### Passo 6 – Ispezionare database, endpoint o log (opzionale)

Per controllare direttamente le tabelle create su PostgreSQL (es. nel database di `recensioni-seguite`):
```bash
docker compose exec postgres psql -U postgres -d recensioni_seguite_db -c "\dt"
```

Per seguire i log in tempo reale dei servizi:
```bash
docker compose logs -f recensioni recensioni-seguite
```

Endpoint principali raggiungibili anche da browser tramite API Gateway:
* Tutti gli album: `http://127.0.0.1:8080/album/album`
* Tutte le recensioni: `http://127.0.0.1:8080/recensioni/recensioni`
* Tutte le connessioni: `http://127.0.0.1:8080/connessioni/connessioni`
* Recensioni seguite da Alice: `http://127.0.0.1:8080/recensioni-seguite/recensioniseguite/Alice`

*(Il doppio segmento come `/album/album` è dovuto al prefisso della rotta del Gateway, rimosso tramite `StripPrefix=1` prima di inoltrare la richiesta al microservizio).*

---

### Passo 7 – Arrestare l'applicazione

- **Arresto mantenendo i volumi dati (PostgreSQL e Kafka):**
  ```bash
  export POSTGRES_PASSWORD=postgres
  docker compose down
  ```
- **Arresto con pulizia completa di container, reti e volumi:**
  ```bash
  export POSTGRES_PASSWORD=postgres
  docker compose down -v
  ```

---

## Scelte tecniche della configurazione Docker

* **Dockerfile multi-stage condiviso ([Dockerfile](Dockerfile)):** costruisce ciascuno dei 5 servizi Java passando `--build-arg SERVICE=nome-servizio` (`album`, `recensioni`, `connessioni`, `recensioni-seguite`, `api-gateway`). Il primo stadio (`gradle:8.14.3-jdk21-alpine`) compila il JAR eseguibile del singolo modulo; il secondo stadio (`eclipse-temurin:21.0.9_10-jre-alpine-3.22`) copia solo `/app/app.jar` e lo esegue con l'utente non privilegiato `app` (`UID 10001`). Il file [.dockerignore](.dockerignore) esclude `.git`, directory `build/`, cache Gradle e documentazione dal contesto di build.
* **Isolamento delle reti (22 reti bridge):** `docker-compose.yml` definisce `1` rete esterna (`public`, collegata al solo `api-gateway` su `127.0.0.1:8080:8080`) e `21` reti interne (`internal: true`) che collegano esclusivamente le coppie di container autorizzate a comunicare (Gateway, Consul, PostgreSQL, Kafka e canali REST). L'inoltro IPv4 (`net.ipv4.ip_forward=0`) è disabilitato nei container. I diagrammi della topologia base sono in [docs/network/](docs/network/).
* **Consul e bilanciamento delle 2 repliche:** `recensioni-seguite` è configurato con `deploy.replicas: 2` senza `container_name` fisso né `instance-id` statico, in modo che entrambe le istanze si registrino con identificativo univoco su Consul e vengano bilanciate dall'API Gateway (`lb://recensioni-seguite` con `query-passing=true`).
* **Persistenza su PostgreSQL e Kafka:** PostgreSQL (`postgres:18-alpine`) salva i dati nel volume `postgres-data`; al primo avvio, [docker/postgres/init-databases.sh](docker/postgres/init-databases.sh) crea 4 database e 4 utenze dedicate (`album_db`, `recensioni_db`, `connessioni_db`, `recensioni_seguite_db`). Kafka (`bitnamilegacy/kafka:4.0.0-debian-12-r10`) salva log e metadati dei topic nel volume `kafka-data`.
* **Sicurezza e risorse:** tutti i container girano senza privilegi di root (`10001:10001` per i servizi Java, `100:1000` per Consul, `70:70` per PostgreSQL), con filesystem radice in sola lettura (`read_only: true`), `no-new-privileges:true`, capabilities rimosse (`cap_drop: [ALL]`) e directory temporanee su `tmpfs` (`noexec,nosuid,nodev`).

| Variabile | Predefinito | Descrizione |
|---|---|---|
| `POSTGRES_PASSWORD` | Obbligatoria | Password amministrativa PostgreSQL |
| `APP_MEMORY_LIMIT` / `APP_CPU_LIMIT` | `768m` / `1.0` | Limiti per singolo container Java |
| `CONSUL_MEMORY_LIMIT` / `CONSUL_CPU_LIMIT` | `256m` / `0.75` | Limiti per Consul |
| `KAFKA_MEMORY_LIMIT` / `KAFKA_CPU_LIMIT` | `768m` / `1.0` | Limiti per Kafka |
| `POSTGRES_MEMORY_LIMIT` / `POSTGRES_CPU_LIMIT` | `512m` / `1.0` | Limiti per PostgreSQL |

---

## Risoluzione dei problemi comuni

| Problema | Soluzione |
|---|---|
| `Cannot connect to the Docker daemon` / pipe non trovata | Avviare Docker Desktop (o `sudo systemctl start docker` su Linux) e controllare con `docker info`. |
| `POSTGRES_PASSWORD is missing a value` | Esportare `POSTGRES_PASSWORD` nel terminale prima di lanciare `docker compose`. |
| Porta `8080` già occupata | Fermare eventuali processi locali avviati con `start-bettermusic.sh` prima di avviare Docker Compose. |
| Build lenta o memoria insufficiente | Serializzare la build con `COMPOSE_PARALLEL_LIMIT=1 bash ./start-docker.sh`. |