# Laboratorio HDFS y YARN

Clúster de Hadoop 3.4.1 con Docker para practicar con HDFS y YARN.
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
