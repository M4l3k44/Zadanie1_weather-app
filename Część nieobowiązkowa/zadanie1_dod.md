# Zadanie 1 – Część Nieobowiązkowa (poziom 2)

## Analiza CVE

```bash
docker scout cves jmalek623/weather-app:1.0.0
```

## Polecenia

### a) Utworzenie buildera z driverem docker-container

```bash
docker buildx create --name mybuilder --driver docker-container --use
docker buildx inspect --bootstrap
docker buildx ls
```

### b) Budowanie obrazu multi-platform z cache 

```bash
docker buildx build --builder mybuilder --platform linux/amd64,linux/arm64 --cache-to type=inline --cache-from type=registry,ref=jmalek623/weather-app:1.0.0-multi --tag jmalek623/weather-app:1.0.0-multi --push .
```

### d) Weryfikacja manifestu – potwierdzenie obu platform

```bash
docker buildx imagetools inspect jmalek623/weather-app:1.0.0-multi
```
