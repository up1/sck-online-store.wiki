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


## 4. Monitoring of Server or Node
* [Node exporter](https://github.com/prometheus/node_exporter)
* [Prometheus](https://prometheus.io/)
* [Grafana](https://grafana.com/)
  * [Node Exporter Full](https://grafana.com/grafana/dashboards/1860-node-exporter-full/)

```
$docker compose up -d node_exporter
```

URL of node metric
* http://localhost:9100/

## 5. Monitoring of Store service
* Develop with Go + Gin framework
  * [Gin metric](https://github.com/penglongli/gin-metrics)
* Metric of service
  * http://localhost:8000/metrics
* Grafana dashboard
  * [Go gin metric](https://github.com/penglongli/gin-metrics/tree/master/grafana)


## 6. Try to explain and analyze SQL query
```
SELECT count(*) FROM store.products;

SELECT id,product_name,product_price,image_url 
FROM store.products 
WHERE product_name like '%bal%'
LIMIT 100 OFFSET 0;

EXPLAIN SELECT id,product_name,product_price,image_url 
FROM store.products 
WHERE product_name like '%bal%'
LIMIT 100 OFFSET 0;

```

### Add 10,000 rows into products table
```
INSERT INTO store.products (product_name, product_brand, stock, product_price, image_url)
SELECT
    CONCAT('Product ', LPAD(FLOOR(RAND() * 1000000), 6, '0')),
    CONCAT('Brand ', LPAD(FLOOR(RAND() * 1000), 3, '0')),
    FLOOR(RAND() * 1000),
    ROUND(RAND() * 100, 2),
    CONCAT('https://example.com/images/product_', LPAD(FLOOR(RAND() * 1000000), 6, '0'), '.jpg')
FROM
    (SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9 UNION ALL SELECT 10) AS a,
    (SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9 UNION ALL SELECT 10) AS b,
    (SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9 UNION ALL SELECT 10) AS c,
    (SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9 UNION ALL SELECT 10) AS d
LIMIT 10000;  
```



