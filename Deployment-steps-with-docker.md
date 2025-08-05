# Deployment steps with docker


## 1. Start Database with MySQL
```
$docker compose up -d db
$docker compose ps
```

## 2. Stort service
```
$docker compose build store-service
$docker compose up -d store-service
$docker compose ps
```

## 3. Point service
```
$docker compose build point-service
$docker compose up -d point-service
$docker compose ps
```

## 4. Thirdparty service
```
$docker compose build thirdparty
$docker compose up -d thirdparty
$docker compose ps
```

## 5. Store web
```
$docker compose build store-web
$docker compose up -d store-web
$docker compose ps
```

## 6. Web server as NGINX
```
$docker compose build nginx
$docker compose up -d nginx
$docker compose ps
```