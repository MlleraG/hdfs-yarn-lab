# Laboratorio HDFS, YARN y Hive

Clúster de Hadoop 3.4.1 con Docker: HDFS, YARN, MapReduce y Hive con metastore en PostgreSQL.
Tiene un NameNode, tres DataNodes, ResourceManager, NodeManager e HistoryServer.

## Arrancar

```bash
docker compose up -d
```

La primera vez, el NameNode se formatea solo.

## Webs

- HDFS: http://localhost:9870
- YARN: http://localhost:8088
- HistoryServer: http://localhost:19888

## Parar

```bash
docker compose down
```

## Hive

El laboratorio incluye HDFS + YARN + MapReduce + Hive, con el metastore en
PostgreSQL. PostgreSQL guarda solo los metadatos (tablas, columnas y rutas);
los datos viven en HDFS.

| Servicio | Imagen | Puertos |
|---|---|---|
| namenode | apache/hadoop:3.4.1 | 9870 (web), 9000 |
| datanode1, 2 y 3 | apache/hadoop:3.4.1 | 9864, 9865, 9866 |
| resourcemanager | apache/hadoop:3.4.1 | 8088 (web) |
| nodemanager | apache/hadoop:3.4.1 | - |
| historyserver | apache/hadoop:3.4.1 | 19888 (web) |
| hive-metastore-db | postgres:16 | 5432 |
| hive-metastore | apache/hive:4.0.1 | 9083 |
| hive-server2 | apache/hive:4.0.1 | 10000, 10002 (web) |
| hadoop-libs | apache/hadoop:3.4.1 | - (copia Hadoop y termina) |

### Arranque

    docker compose up -d
    docker compose ps -a

Orden: PostgreSQL (unos 10 s), metastore (unos 20 s) y HiveServer2 (unos
2 minutos). Es normal que hadoop-libs quede como Exited (0).

### Subir el texto a HDFS

    docker compose exec -T namenode hdfs dfs -mkdir -p /data/input
    docker compose exec -T namenode hdfs dfs -put -f - /data/input/fortunata_y_jacinta.txt < data_sample/fortunata_y_jacinta.txt

### Ejecutar las consultas

    docker compose exec -T -e LANG=C.UTF-8 -e LC_ALL=C.UTF-8 hive-server2 beeline -u 'jdbc:hive2://hive-server2:10000' -n hive -f /sql/01_fortunata_hiveql.sql

### Empezar de cero (borra HDFS y el catálogo)

    docker compose down -v
    rm -rf data
