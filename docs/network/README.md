# Schemi e legenda

Gli schemi seguono il layout orizzontale `LR`.
[overview.mmd](overview.mmd) descrive i flussi applicativi;
[docker-networks.mmd](docker-networks.mmd) rappresenta separatamente tutte le `<N>` reti.
Sono generati da `docker compose config --format json`, non da una seconda
configurazione della topologia. La [matrice](network-matrix.md) è generata dallo
stesso comando. Gli SVG sono rappresentazioni equivalenti esportate con Graphviz:
[panoramica](overview.svg), [reti Docker](docker-networks.svg).

- Rettangolo azzurro: servizio/container dello stack (9 container totali: le applicazioni
  ascoltano internamente su 8080, con `recensioni-seguite` scalato a 2 repliche; Consul
  espone HTTP API su 8500, Kafka ascolta su 9092 e PostgreSQL ascolta su 5432).
- Ellisse gialla: bridge privata `internal: true`; ogni ellisse è una rete distinta.
- Ellisse verde: bridge `public`, collegata soltanto all'API Gateway.
- Collegamento senza freccia nel dettaglio: appartenenza alla rete, bidirezionale.
- Freccia continua nella panoramica: flusso applicativo (instradamento HTTP dall'API
  Gateway verso i backend e comunicazione asincrona tramite topic Apache Kafka su 9092),
  non policy firewall direzionale.
- Freccia tratteggiata verso Consul: registrazione/query; Consul effettua gli
  healthcheck HTTP nella direzione inversa sulla stessa rete dedicata.
- Freccia tratteggiata verso PostgreSQL: connessioni TCP 5432 attive tramite reti
  interne distinte per ciascun microservizio (`album_db`, `recensioni_db`,
  `connessioni_db`, `recensioni_seguite_db`). Gateway, Consul e Kafka non hanno
  collegamenti diretti con PostgreSQL.
- Collegamento host: unico publishing applicativo, `127.0.0.1:8080:8080`.

Le reti separano connettività diretta, non identità, autorizzazione o cifratura.
Il forwarding IP è disattivato nei container, ma restano percorsi applicativi
indiretti tramite Gateway e healthcheck amministrativi Consul. I diagrammi non
certificano l'isolamento di un workload compromesso. Vedere [DOCKER.md](../../DOCKER.md)
e il [rapporto verifiche](verification.md) per limiti e prove mancanti.

Rigenerazione: `export POSTGRES_PASSWORD=postgres && python3 docker/scripts/generate-network-docs.py`
dalla root; aggiungere `--check` per rilevare divergenze senza modificare file. Gli SVG vengono
esportati quando è disponibile `dot`; non richiedono strumenti nei container runtime.