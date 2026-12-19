# BETTERMUSIC

Progetto del corso di **Architettura dei Sistemi Software** – Anno Accademico **2026/2027**.

## Componenti del gruppo
- Tommaso De Angelis (matricola 605955)
- Emanuele Marzano (matricola 566201)
- Simone Coggio (senza matricola)
- Daniele Villa (matricola 590913)

---

## Descrizione del progetto

*BetterMusic* è un social network a microservizi per la condivisione di recensioni di album musicali. Gli utenti del sistema possono scrivere e pubblicare recensioni e seguire specifici recensori, artisti o generi musicali, visualizzando le recensioni di proprio interesse.

A partire dall'applicazione base del corso (basata su chiamate REST sincrone e database HSQLDB in memoria), abbiamo esteso il sistema con:
1. **Comunicazione asincrona tramite Apache Kafka** con copie locali dei dati, affiancata alla modalità REST originale tramite configurazione.
2. **Cancellazione delle recensioni** (`DELETE /recensioni/{id}`) con propagazione asincrona dell'evento di eliminazione verso `recensioni-seguite`.
3. **Rilascio containerizzato con Docker Compose**, avviando l'intera applicazione su reti isolate con **2 repliche** di `recensioni-seguite` bilanciate tramite Consul e API Gateway.
4. **Persistenza su PostgreSQL** containerizzato, sostituendo HSQLDB con un database dedicato per ciascun microservizio.

---

## Microservizi ed endpoint REST

- **`album`:** gestisce gli album musicali (`id`, `titolo`, `artista`, lista di `generi`). Titolo e artista identificano univocamente un album.
  - `POST /album` – aggiunge un nuovo album (dati `titolo`, `artista` e `generi`)
  - `GET /album/{id}` – trova un album dato l'`id`
  - `GET /album` – trova tutti gli album
  - `GET /cercaalbum?titolo={titolo}&artista={artista}` – trova un album dati titolo e artista
  - `GET /cercaalbum/artista/{artista}` – trova tutti gli album di un certo artista
  - `GET /cercaalbum/genere/{genere}` – trova tutti gli album di un certo genere

- **`recensioni`:** gestisce le recensioni (`id`, `recensore`, `idAlbum`, `testo` completo, `sunto`). Le operazioni che restituiscono più recensioni usano il formato breve (privo del `testo` completo).
  - `POST /recensioni` – aggiunge una nuova recensione (dati `recensore`, `titoloAlbum`, `artistaAlbum`, `testo` e `sunto`)
  - `GET /recensioni/{id}` – trova una recensione dato l'`id` (con il testo completo)
  - `GET /recensioni` – trova tutte le recensioni (in formato breve)
  - `GET /cercarecensioni/album/{idAlbum}` – trova tutte le recensioni di un album (in formato breve)
  - `GET /cercarecensioni/recensore/{recensore}` – trova tutte le recensioni di un recensore (in formato breve)
  - `DELETE /recensioni/{id}` – elimina una recensione dato l'`id` (`200 OK` con i dati della recensione eliminata, oppure `404 Not Found` se non presente)

- **`connessioni`:** gestisce le terne *utente-seguito-ruolo*, dove `ruolo` può essere `ARTISTA`, `RECENSORE` oppure `GENERE` (ad esempio *Alice – Pink Floyd – ARTISTA*).
  - `POST /connessioni` – aggiunge una nuova connessione *utente-seguito-ruolo*
  - `GET /connessioni` – trova tutte le connessioni
  - `GET /connessioni/{utente}` – trova tutte le connessioni di un certo utente
  - `GET /connessioni/{utente}/{ruolo}` – trova tutte le connessioni di un certo utente relative a un certo ruolo
  - `DELETE /connessioni` – cancella una connessione *utente-seguito-ruolo*

- **`recensioni-seguite`:** consente a un utente di ottenere le recensioni degli artisti, dei recensori e dei generi musicali che segue.
  - `GET /recensioniseguite/{utente}` – trova tutte le recensioni seguite da `utente` (in formato breve)

- **`api-gateway` (porta `8080`):** espone all'esterno tutti i microservizi tramite service discovery su Consul:
  - `/album/**` → servizio `album` (es. `GET /album/album/{id}`)
  - `/recensioni/**` → servizio `recensioni` (es. `GET /recensioni/recensioni`, `DELETE /recensioni/recensioni/{id}`)
  - `/connessioni/**` → servizio `connessioni` (es. `GET /connessioni/connessioni/{utente}`)
  - `/recensioni-seguite/**` → servizio `recensioni-seguite` (es. `GET /recensioni-seguite/recensioniseguite/{utente}`)

---

## Scelte progettuali

### 1. Comunicazione asincrona con Kafka (Punto 1)
Per rendere `recensioni-seguite` e `recensioni` indipendenti dalle chiamate REST sincrone verso gli altri servizi, abbiamo affiancato all'implementazione REST originale una versione basata su **Apache Kafka**, selezionabile da configurazione senza modificare le API REST esposte:

- **Eventi di dominio (`*-api`) e canali Kafka:**
  - **`album-api`:** alla creazione di un album (`POST /album`), `AlbumKafkaEventPublisher` pubblica `AlbumCreatedEvent` (`id`, `titolo`, `artista`, `generi`) sul topic `album-service-event-channel`.
  - **`recensioni-api`:** alla creazione o eliminazione di una recensione, `RecensioniKafkaEventPublisher` pubblica rispettivamente `RecensioneCreatedEvent` (`id`, `recensore`, `idAlbum`, `sunto`) e `RecensioneDeletedEvent` (`id`) sul topic `recensioni-service-event-channel`.
  - **`connessioni-api`:** alla creazione o cancellazione di una connessione, `ConnessioniKafkaEventPublisher` pubblica rispettivamente `ConnessioneCreatedEvent` e `ConnessioneDeletedEvent` (`id`, `utente`, `seguito`, `ruolo`) sul topic `connessioni-service-event-channel`.
- **Copie locali dei dati su PostgreSQL:**
  - **`recensioni` (`recensioni_db`):** tramite `AlbumEventListener` ascolta `album-service-event-channel` e salva una copia locale degli album. Quando è attiva la modalità Kafka (`asw.recensioni.albumclient.implementation=kafka`), `AlbumLocalAdapter` cerca l'album per titolo e artista direttamente nel database locale al momento di creare una recensione, evitando chiamate REST sincrone verso `album`.
  - **`recensioni-seguite` (`recensioni_seguite_db`):** tramite `AlbumEventListener`, `ConnessioniEventListener` e `RecensioniEventListener` sottoscrive tutti e tre i topic Kafka e mantiene aggiornate le proprie tabelle locali di album, connessioni e recensioni. Quando è selezionata `RecensioniSeguiteServiceKafkaBasedImpl` (`asw.recensioniseguiteservice.implementation`), `GET /recensioniseguite/{utente}` interroga esclusivamente `recensioni_seguite_db` senza invocare gli altri servizi.
- **Gestione della cancellazione delle connessioni:** quando viene eseguita `DELETE /connessioni`, il servizio `connessioni` rimuove la connessione dal proprio database e pubblica `ConnessioneDeletedEvent`. Alla ricezione dell'evento, `ConnessioniEventListener` in `recensioni-seguite` cancella la corrispondente terna (`utente`, `seguito`, `ruolo`) dalla replica locale, così le interrogazioni successive escludono subito le recensioni del soggetto smesso di seguire.

### 2. Cancellazione di una recensione (Punto 2)
- **Endpoint REST (`recensioni`):** in `RecensioniController` e `RecensioniService` / `RecensioniServiceImpl` abbiamo aggiunto l'operazione `DELETE /recensioni/{recensioneId}`. Se la recensione esiste in `recensioni_db`, viene eliminata e restituita con stato `200 OK` (nel formato `RecensioneResponse`, coerentemente con `DELETE /connessioni`); se l'`id` non esiste, viene restituito `404 Not Found`.
- **Instradamento tramite API Gateway:** l'operazione è esposta sull'URL `DELETE /recensioni/recensioni/{recensioneId}` attraverso la rotta `Path=/recensioni/**` (`StripPrefix=1`), già configurata nel gateway.
- **Propagazione asincrona:** dopo aver rimosso la recensione dal database, `RecensioniServiceImpl.deleteRecensione(Long id)` delega a `RecensioniEventPublisherPort` (`RecensioniKafkaEventPublisher`) la pubblicazione di `RecensioneDeletedEvent` sul topic `recensioni-service-event-channel`.
- **Aggiornamento di `recensioni-seguite`:**
  - in **modalità REST** (`RecensioniSeguiteServiceRestBasedImpl`), l'aggiornamento è immediato perché `recensioni-seguite` interroga `recensioni` a ogni richiesta;
  - in **modalità Kafka** (`RecensioniSeguiteServiceKafkaBasedImpl`), `RecensioniEventListener` intercetta `RecensioneDeletedEvent` e rimuove la recensione corrispondente da `recensioni_seguite_db` (se il messaggio arriva più volte o la recensione è già stata rimossa, l'operazione viene ignorata senza errori).

### 3. Rilascio con Docker e persistenza su PostgreSQL (Punto 3 ed estensione)
L'intera applicazione può essere eseguita in container tramite `docker-compose.yml` (guida dettagliata in [DOCKER.md](DOCKER.md)):
- **Dockerfile condiviso (`Dockerfile`):** build multi-stage parametrica sull'argomento `SERVICE` che compila il JAR di ciascuno dei 5 servizi con Gradle / JDK 21 e lo esegue su runtime JRE 21 Alpine con utente non-root.
- **Orchestrazione e 2 repliche (`docker-compose.yml`):** avvia `consul`, `kafka`, `postgres`, `api-gateway`, i microservizi applicativi e **2 istanze** di `recensioni-seguite` (`replicas: 2`), entrambe registrate su Consul e bilanciate dall'API Gateway.
- **Database PostgreSQL separati (`docker/postgres/init-databases.sh`):** sostituisce HSQLDB con un container `postgres:18-alpine` (volume `postgres-data`) che inizializza 4 database e 4 utenze dedicate per singolo servizio (`album_db`, `recensioni_db`, `connessioni_db`, `recensioni_seguite_db`).
- **Isolamento di rete:** i container comunicano su reti Docker separate in base alle sole dipendenze necessarie, esponendo sull'host unicamente `127.0.0.1:8080`.

---

## Guida operativa: avvio e dimostrazione

### Prerequisiti
- Docker e Docker Compose (`curl` e `jq` per eseguire gli script di test);
- Java 21 e Gradle (necessari solo per la Modalità B in locale sull'host).

---

### Modalità A: Esecuzione completa con Docker Compose (Kafka + PostgreSQL + 2 repliche)
Per i dettagli tecnici sulla configurazione containerizzata si rimanda a [DOCKER.md](DOCKER.md).

1. **Avviare l'intero stack (Consul, Kafka, PostgreSQL, API Gateway, microservizi e 2 istanze di `recensioni-seguite`):**
   ```bash
   export POSTGRES_PASSWORD=postgres
   bash ./start-docker.sh
   ```
   *Risultato atteso:* tutti e 9 i container risultano `Up (healthy)` e viene stampato `BetterMusic disponibile su http://127.0.0.1:8080` *(su Windows PowerShell è disponibile anche `.\start-docker.ps1`)*.

2. **Verificare che Consul rilevi entrambe le repliche attive di `recensioni-seguite`:**
   ```bash
   docker compose exec consul curl -s localhost:8500/v1/health/service/recensioni-seguite?passing | jq 'length'
   ```
   *Risultato atteso:* `2`

3. **Eseguire il ciclo completo dei test** (comandi nella sezione *Test e verifiche* più in basso):
   - Esegui il **Test 1 – Test minimale** (`5, 6, 5` → `5, 6, 5` → `6, 8, 7` → `7, 5, 8`).
   - Azzera i volumi Docker, riavvia lo stack e crea il topic degli album prima del test di cancellazione:
     ```bash
     export POSTGRES_PASSWORD=postgres
     docker compose down -v && bash ./start-docker.sh
     docker compose exec kafka kafka-topics.sh \
       --bootstrap-server localhost:9092 \
       --create --if-not-exists \
       --topic album-service-event-channel && sleep 2
     ```
   - Esegui il **Test 2 – Test di cancellazione recensioni** (`5, 6, 5` → `4, 4, 4` e `404` su ID `999`).
   - Subito dopo (con le 4 recensioni rimaste), esegui il **Test 3 – Indipendenza dalle chiamate REST** (risposta `4` anche con `album`, `recensioni` e `connessioni` arrestati).

4. **Arrestare lo stack e rimuovere container e volumi dati:**
   ```bash
   export POSTGRES_PASSWORD=postgres
   docker compose down -v
   ```
   *Risultato atteso:* rimozione completa di container, reti e volumi (`postgres-data` e `kafka-data`).

---

### Modalità B: Esecuzione in locale sull'host (Modalità REST e Modalità Kafka)

#### 1. Preparazione dell'infrastruttura locale (da eseguire una sola volta)
Compila il progetto, avvia Consul, Kafka e PostgreSQL con i 4 database e configura l'IP per Consul (necessario in WSL2/Linux):

```bash
gradle build
bash ./start-consul.sh
(cd kafka/docker && bash ./start-kafka.sh)
docker run -d --name bettermusic-local-postgres -p 127.0.0.1:5432:5432 \
  -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=postgres \
  -e ALBUM_DB_USER=album_user -e ALBUM_DB_PASSWORD=postgres \
  -e RECENSIONI_DB_USER=recensioni_user -e RECENSIONI_DB_PASSWORD=postgres \
  -e CONNESSIONI_DB_USER=connessioni_user -e CONNESSIONI_DB_PASSWORD=postgres \
  -e SEGUITE_DB_USER=seguite_user -e SEGUITE_DB_PASSWORD=postgres \
  -v "$(pwd)/docker/postgres/init-databases.sh:/docker-entrypoint-initdb.d/init-databases.sh:ro" \
  postgres:18-alpine
export SPRING_CLOUD_CONSUL_DISCOVERY_PREFER_IP_ADDRESS=true
export SPRING_CLOUD_CONSUL_DISCOVERY_IP_ADDRESS=$(hostname -I | awk '{print $1}')
```
*Risultato atteso:* `BUILD SUCCESSFUL` e tre container attivi in `docker ps` (`bettermusic-local-consul-1`, `bettermusic-kafka-1`, `bettermusic-local-postgres`).

*(Nota: i due blocchi seguenti sono indipendenti e possono essere eseguiti in qualsiasi ordine; i log applicativi vengono salvati in `/tmp/bettermusic.log` per mantenere pulito il terminale).*

---

#### 2A. Esecuzione e test in Modalità REST

1. **Avviare i microservizi in modalità REST:**
   ```bash
   export ASW_RECENSIONISEGUITESERVICE_IMPLEMENTATION=RecensioniSeguiteServiceRestBasedImpl
   export ASW_RECENSIONI_ALBUMCLIENT_IMPLEMENTATION=rest
   bash ./start-bettermusic.sh > /tmp/bettermusic.log 2>&1
   sleep 20
   curl -s localhost:8500/v1/health/state/passing | jq '[.[] | select(.ServiceName != "")] | length'
   ```
   *Risultato atteso:* `5` (tutti e 5 i servizi Java sono attivi e registrati su Consul).

2. **Eseguire i test** (comandi nella sezione *Test e verifiche* più in basso):
   - Esegui il **Test 1 – Test minimale** (`5, 6, 5` → `5, 6, 5` → `6, 8, 7` → `7, 5, 8`).
   - Azzera i 4 database e riavvia REST prima del test di cancellazione:
     ```bash
     bash ./stop-bettermusic.sh && sleep 2
     docker exec bettermusic-local-postgres psql -U postgres \
       -c "DROP DATABASE IF EXISTS album_db;" \
       -c "DROP DATABASE IF EXISTS recensioni_db;" \
       -c "DROP DATABASE IF EXISTS connessioni_db;" \
       -c "DROP DATABASE IF EXISTS recensioni_seguite_db;" \
       -c "CREATE DATABASE album_db OWNER album_user;" \
       -c "CREATE DATABASE recensioni_db OWNER recensioni_user;" \
       -c "CREATE DATABASE connessioni_db OWNER connessioni_user;" \
       -c "CREATE DATABASE recensioni_seguite_db OWNER seguite_user;"
     bash ./start-bettermusic.sh > /tmp/bettermusic.log 2>&1
     sleep 20
     ```
   - Esegui il **Test 2 – Test di cancellazione recensioni** (`5, 6, 5` → `4, 4, 4` e `404` su ID `999`).

3. **Arrestare REST e pulire i database (lascia l'ambiente pronto per la Modalità Kafka):**
   ```bash
   bash ./stop-bettermusic.sh && sleep 2
   docker exec bettermusic-local-postgres psql -U postgres \
     -c "DROP DATABASE IF EXISTS album_db;" \
     -c "DROP DATABASE IF EXISTS recensioni_db;" \
     -c "DROP DATABASE IF EXISTS connessioni_db;" \
     -c "DROP DATABASE IF EXISTS recensioni_seguite_db;" \
     -c "CREATE DATABASE album_db OWNER album_user;" \
     -c "CREATE DATABASE recensioni_db OWNER recensioni_user;" \
     -c "CREATE DATABASE connessioni_db OWNER connessioni_user;" \
     -c "CREATE DATABASE recensioni_seguite_db OWNER seguite_user;"
   ```
   *Risultato atteso:* processi Java arrestati e stampa di `DROP DATABASE` (x4) e `CREATE DATABASE` (x4).

---

#### 2B. Esecuzione e test in Modalità Kafka

1. **Avviare i microservizi in modalità Kafka:**
   ```bash
   export ASW_RECENSIONISEGUITESERVICE_IMPLEMENTATION=RecensioniSeguiteServiceKafkaBasedImpl
   export ASW_RECENSIONI_ALBUMCLIENT_IMPLEMENTATION=kafka
   bash ./start-bettermusic.sh > /tmp/bettermusic.log 2>&1
   sleep 20
   curl -s localhost:8500/v1/health/state/passing | jq '[.[] | select(.ServiceName != "")] | length'
   ```
   *Risultato atteso:* `5` (tutti e 5 i servizi Java sono attivi e registrati su Consul).

2. **Eseguire i test** (comandi nella sezione *Test e verifiche* più in basso):
   - Esegui il **Test 1 – Test minimale** (`5, 6, 5` → `5, 6, 5` → `6, 8, 7` → `7, 5, 8`).
   - Azzera i 4 database e riavvia Kafka prima del test di cancellazione:
     ```bash
     bash ./stop-bettermusic.sh && sleep 2
     docker exec bettermusic-local-postgres psql -U postgres \
       -c "DROP DATABASE IF EXISTS album_db;" \
       -c "DROP DATABASE IF EXISTS recensioni_db;" \
       -c "DROP DATABASE IF EXISTS connessioni_db;" \
       -c "DROP DATABASE IF EXISTS recensioni_seguite_db;" \
       -c "CREATE DATABASE album_db OWNER album_user;" \
       -c "CREATE DATABASE recensioni_db OWNER recensioni_user;" \
       -c "CREATE DATABASE connessioni_db OWNER connessioni_user;" \
       -c "CREATE DATABASE recensioni_seguite_db OWNER seguite_user;"
     bash ./start-bettermusic.sh > /tmp/bettermusic.log 2>&1
     sleep 20
     ```
   - Esegui il **Test 2 – Test di cancellazione recensioni** (`5, 6, 5` → `4, 4, 4` e `404` su ID `999`).
   - Subito dopo (con le 4 recensioni rimaste), esegui il **Test 3 – Indipendenza dalle chiamate REST** (risposta `4` anche dopo aver terminato `album.jar`, `recensioni.jar` e `connessioni.jar`).

3. **Arrestare Kafka e pulire i database (lascia l'ambiente pronto per la Modalità REST):**
   ```bash
   bash ./stop-bettermusic.sh && sleep 2
   docker exec bettermusic-local-postgres psql -U postgres \
     -c "DROP DATABASE IF EXISTS album_db;" \
     -c "DROP DATABASE IF EXISTS recensioni_db;" \
     -c "DROP DATABASE IF EXISTS connessioni_db;" \
     -c "DROP DATABASE IF EXISTS recensioni_seguite_db;" \
     -c "CREATE DATABASE album_db OWNER album_user;" \
     -c "CREATE DATABASE recensioni_db OWNER recensioni_user;" \
     -c "CREATE DATABASE connessioni_db OWNER connessioni_user;" \
     -c "CREATE DATABASE recensioni_seguite_db OWNER seguite_user;"
   ```
   *Risultato atteso:* processi Java arrestati e stampa di `DROP DATABASE` (x4) e `CREATE DATABASE` (x4).

---

#### 3. Arresto dell'infrastruttura locale (al termine delle prove in locale)
```bash
bash ./stop-bettermusic.sh
bash ./stop-consul.sh
docker rm -f bettermusic-local-postgres
(cd kafka/docker && bash ./stop-kafka.sh)
gradle --stop
```
*Risultato atteso:* arresto e rimozione di tutti i processi locali e dei container di supporto.

---

## Test e verifiche (conteggi attesi)

I comandi seguenti producono gli **stessi identici risultati** in Modalità A (Docker Compose), in Modalità B – REST e in Modalità B – Kafka.

### Test 1 – Test minimale (partendo da database vuoti)

**Passo 1 – Popolamento iniziale dei database:**
```bash
./do-init-albums.sh && sleep 3
./do-init-recensioni.sh && ./do-init-connessioni.sh && sleep 1
./run-sample-queries.sh | tail -n 15
```
*Risultato atteso:* vengono inseriti 6 album, 6 recensioni e 14 connessioni; i conteggi finali sono **Alice: `5`**, **Bob: `6`**, **Carlo: `5`**.

**Passo 2 – Aggiunta nuovi album (ancora senza recensioni):**
```bash
./do-update-albums.sh && sleep 1
./run-sample-queries.sh | tail -n 15
```
*Risultato atteso:* vengono aggiunti 2 nuovi album; i conteggi restano invariati a **Alice: `5`**, **Bob: `6`**, **Carlo: `5`**.

**Passo 3 – Aggiunta nuove recensioni:**
```bash
./do-update-recensioni.sh && sleep 1
./run-sample-queries.sh | tail -n 15
```
*Risultato atteso:* vengono aggiunte 3 nuove recensioni; i conteggi salgono a **Alice: `6`**, **Bob: `8`**, **Carlo: `7`**.

**Passo 4 – Aggiornamento connessioni (aggiunte + rimozione connessione di Bob verso `OndaRock`):**
```bash
./do-update-connessioni.sh && sleep 1
./run-sample-queries.sh | tail -n 15
```
*Risultato atteso:* vengono aggiunte 4 connessioni ed eliminata 1 connessione di Bob; i conteggi diventano **Alice: `7`**, **Bob: `5`**, **Carlo: `8`**.

---

### Test 2 – Test di cancellazione delle recensioni (`run-test-delete-recensioni.sh`)

Partendo da database vuoti *(in Docker Compose azzerare prima volumi e topic con il blocco seguente; in locale usare il comando di reset indicato in 2A/2B)*:
```bash
export POSTGRES_PASSWORD=postgres
docker compose down -v && bash ./start-docker.sh
docker compose exec kafka kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --create --if-not-exists \
  --topic album-service-event-channel && sleep 2
```
*Risultato atteso:* stack Docker riavviato pulito e topic Kafka pronto.

Eseguire lo script automatico di verifica:
```bash
./run-test-delete-recensioni.sh
```
*Risultato atteso:*
- **Popolamento e verifica iniziale:** lo script esegue `./do-init-bettermusic-db.sh` e verifica **6** recensioni totali nel sistema e conteggi iniziali **Alice: `5`**, **Bob: `6`**, **Carlo: `5`**.
- **Cancellazione (`./do-delete-recensioni.sh`):** elimina tramite `DELETE /recensioni/recensioni/{id}` la recensione **ID 2** (*Woody* su *The Wall* dei *Pink Floyd*, genere *Progressive Rock*) e la recensione **ID 6** (*OndaRock* su *Thriller* di *Michael Jackson*, genere *Pop*).
- **Verifica finale (dopo `sleep 2` per la propagazione su Kafka):**
  - recensioni totali rimaste nel sistema: **`4`** (ID 1, 3, 4, 5);
  - **Alice:** scende a **`4`** (perde ID 2 per *ARTISTA*);
  - **Bob:** scende a **`4`** (perde ID 2 e ID 6 per *RECENSORE*);
  - **Carlo:** scende a **`4`** (perde solo ID 6 per *GENERE*, mentre ID 2 era *Progressive Rock* non seguito).

Verificare infine la risposta HTTP su identificativo inesistente:
```bash
curl -s -o /dev/null -w "%{http_code}\n" -X DELETE localhost:8080/recensioni/recensioni/999
```
*Risultato atteso:* `404`

---

### Test 3 – Verifica dell'indipendenza dalle chiamate REST in modalità Kafka

**Obiettivo del test:** dimostrare che, in modalità Kafka, `recensioni-seguite` risponde alle interrogazioni leggendo **esclusivamente** dalla propria replica locale (`recensioni_seguite_db`) e non invoca via REST gli altri microservizi (cosa che invece avverrebbe in modalità REST, causando un errore HTTP se i servizi a monte fossero spenti).

Partendo dallo stato del **Test 2** (in cui Alice segue **4** recensioni):

- **In Modalità A (Docker Compose):**
  ```bash
  docker compose stop album recensioni connessioni
  curl -s localhost:8080/recensioni-seguite/recensioniseguite/Alice | jq length
  docker compose start album recensioni connessioni
  ```
  *Risultato atteso:* `4`

- **In Modalità B (Locale – Modalità Kafka):**
  ```bash
  pkill -f "album.jar|recensioni.jar|connessioni.jar"
  sleep 2
  curl -s localhost:8080/recensioni-seguite/recensioniseguite/Alice | jq length
  ```
  *Risultato atteso:* `4`

---

## Elenco degli script forniti
- `do-init-bettermusic-db.sh` (`do-init-albums.sh`, `do-init-recensioni.sh`, `do-init-connessioni.sh`): popola le basi di dati con i dati di esempio.
- `run-sample-queries.sh`: esegue le interrogazioni di esempio tramite `curl` e stampa i conteggi finali per Alice, Bob e Carlo.
- `do-get-albums.sh`, `do-get-album-per-id.sh`, `do-get-album-per-titolo-e-artista.sh`, `do-get-albums-per-artista.sh`, `do-get-albums-per-genere.sh`: interrogazioni sul servizio `album`.
- `do-get-recensioni.sh`, `do-get-recensioni-per-id-album.sh`, `do-get-recensioni-per-recensore.sh`: interrogazioni sul servizio `recensioni`.
- `do-get-connessioni.sh`, `do-get-connessioni-per-utente.sh`: interrogazioni sul servizio `connessioni`.
- `do-get-recensioni-seguite-per-utente.sh`, `do-get-recensioni-seguite.sh`: interrogazioni sul servizio `recensioni-seguite`.
- `do-update-albums.sh`, `do-update-recensioni.sh`, `do-update-connessioni.sh` (oppure `do-update-bettermusic-db.sh`): aggiornano i dati nelle basi di dati.
- `do-delete-recensioni.sh` e `run-test-delete-recensioni.sh`: verificano la cancellazione delle recensioni (`DELETE /recensioni/{id}`).

---

## Limiti noti
- **Allineamento asincrono in modalità Kafka:** in seguito a una creazione, aggiornamento o cancellazione, `recensioni` e `recensioni-seguite` possono impiegare alcuni millisecondi per allineare le rispettive copie locali su PostgreSQL in attesa della consegna dei messaggi da parte del broker Kafka.
- **Avvio a freddo dei topic Kafka:** con un volume Kafka vuoto, i topic vengono creati automaticamente alla prima pubblicazione; al primissimo avvio è consigliabile attendere 2–3 secondi dopo `./do-init-albums.sh` prima di inserire le recensioni, così da dare tempo al broker di creare il topic e sincronizzare la copia locale in `recensioni`.

---

## Documentazione correlata
- [DOCKER.md](DOCKER.md) – Guida passo-passo all'architettura containerizzata, porte, volumi e sicurezza.
- [docs/network/](docs/network/) – Diagrammi e matrice di isolamento delle reti Docker.
- [kafka/](kafka/) – Note sull'utilizzo di Kafka con Docker e Kubernetes.