# Testing with Store service
* Store service
* MySQL database

## 1. Start database
```
$docker compose up -d db
```

## 2. Start Store service
```
$docker compose up -d store-service
```

## 3. Monitoring of database
* [MySQL exporter](https://github.com/prometheus/mysqld_exporter)
* [Prometheus](https://prometheus.io/)
* [Grafana](https://grafana.com/)

### 3.1 MySQL exporter
```
$docker compose up -d mysql-exporter
```

URL of database metric
* http://localhost:9104

### 3.2 Prometheus
```
$docker compose up -d prometheus
```

URL of prometheus server
* http://localhost:9090
  * Go to menu Status => Targets health

### 3.3 Grafana
```
$docker compose up -d grafana
```

URL of grafana server
* http://localhost:3000/

Add dashboard to Grafana
* [MySQL Exporter Quickstart and Dashboard](https://grafana.com/grafana/dashboards/14057-mysql/)


## 4. Monitoring of Store service
* Develop with Go + Gin framework
  * [Gin metric](https://github.com/penglongli/gin-metrics)
* Metric of service
  * http://localhost:8000/metrics
* Grafana dashboard
  * [Go gin metric](https://github.com/penglongli/gin-metrics/tree/master/grafana)

```
```


## 5. Monitoring of Server or Node
* [Node exporter](https://github.com/prometheus/node_exporter)
* [Prometheus](https://prometheus.io/)
* [Grafana](https://grafana.com/)
  * [Node Exporter Full](https://grafana.com/grafana/dashboards/1860-node-exporter-full/)

```
$docker compose up -d node_exporter
```

URL of node metric
* http://localhost:9100/





