# Zadanie 1 – Część Nieobowiązkowa (poziom 3, +80%)

**Autor:** Jakub Małek  
**GitHub:** https://github.com/jmalek623/weather-app  
**DockerHub:** https://hub.docker.com/r/jmalek623/weather-app  

---

## Wymagania (poziom 3)

- [x] Obraz dla platform `linux/amd64` i `linux/arm64`
- [x] Builder oparty na sterowniku `docker-container`
- [x] Rozszerzony frontend BuildKit (`# syntax=docker/dockerfile:1.7` jako pierwsza linia)
- [x] Kod pobierany z GitHub przez `--mount=type=ssh` (zgodnie z zaleceniami Lab 6)
- [x] Cache eksporter `registry` + backend `registry` w trybie `max`
- [x] Analiza CVE (Docker Scout)

---

## Krok 1 – Przygotowanie kluczy SSH dla GitHub

Zgodnie z dokumentacją z laboratorium 6, do pobierania z repozytoriów GitHub należy używać kluczy SSH.

```bash
# Generacja klucza SSH (algorytm EC zgodnie z zaleceniami GitHub)
ssh-keygen -t ed25519 -C "jmalek623@github" -f ~/.ssh/gh_weather_ed25519

# Rejestracja klucza w agencie SSH
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/gh_weather_ed25519
```

Klucz publiczny `~/.ssh/gh_weather_ed25519.pub` należy dodać do konta GitHub:  
**Settings → SSH and GPG keys → New SSH key**

---

## Krok 2 – Wrzucenie kodu na GitHub

```bash
# W folderze z plikami projektu
git init
git add .
git commit -m "Zadanie 1 - aplikacja pogodowa"
git branch -M main
git remote add origin git@github.com:jmalek623/weather-app.git
git push -u origin main
```

---

## Krok 3 – Utworzenie buildera `docker-container`

Builder oparty na sterowniku `docker-container` uruchamia BuildKit w izolowanym kontenerze i obsługuje multi-platform oraz zaawansowane funkcje cache.

```bash
docker buildx create \
  --name mybuilder \
  --driver docker-container \
  --use

docker buildx inspect --bootstrap
```

Weryfikacja:
```bash
docker buildx ls
# mybuilder *    docker-container    running    linux/amd64, linux/arm64
```

---

## Krok 4 – Budowanie multi-platform z cache registry i SSH

```bash
docker buildx build \
  --builder mybuilder \
  --platform linux/amd64,linux/arm64 \
  --file Dockerfile.multiplatform \
  --ssh default \
  --cache-to   type=registry,ref=jmalek623/weather-app-cache:cache,mode=max \
  --cache-from type=registry,ref=jmalek623/weather-app-cache:cache \
  --tag jmalek623/weather-app:1.0.0 \
  --push \
  .
```

**Opis parametrów:**

| Parametr | Opis |
|---|---|
| `--platform linux/amd64,linux/arm64` | Budowanie dla obu platform jednocześnie |
| `--file Dockerfile.multiplatform` | Dockerfile z rozszerzonym frontendem BuildKit |
| `--ssh default` | Przekazanie klucza SSH z agenta do BuildKit (bezpiecznie – nie trafia do warstw) |
| `--cache-to type=registry,...,mode=max` | Eksport cache do rejestru w trybie `max` – zapisuje wszystkie etapy pośrednie |
| `--cache-from type=registry,...` | Import cache z rejestru przy kolejnych buildach |
| `--push` | Bezpośredni push do DockerHub (wymagane dla multi-platform) |

Przy kolejnym buildzie BuildKit użyje cache – widoczne w logach:
```
=> CACHED [deps 2/2] RUN npm install --omit=dev    0.0s
=> importing cache manifest from jmalek623/weather-app-cache:cache
```

---

## Krok 5 – Weryfikacja manifest multi-platform

```bash
docker buildx imagetools inspect jmalek623/weather-app:1.0.0
```

Oczekiwany wynik:
```
Manifests:
  Platform:  linux/amd64
  Platform:  linux/arm64
```

---

## Krok 6 – Analiza CVE (Docker Scout)

```bash
docker scout cves --only-severity critical,high jmalek623/weather-app:1.0.0
```

Oczekiwany wynik:
```
0C     0H     0M     xL
No critical or high vulnerabilities found.
```

`node:20-alpine` oparty na Alpine Linux minimalizuje powierzchnię ataku. Brak zewnętrznych zależności npm oznacza zero podatności z `node_modules`. Ewentualne podatności LOW w `musl libc` Alpine nie mają znanych exploitów i mogą być zignorowane.

---

## Krok 7 – Weryfikacja cache w rejestrze

```bash
docker buildx imagetools inspect jmalek623/weather-app-cache:cache
```

Tryb `mode=max` zapisuje cache dla wszystkich etapów pośrednich (`fetch`, `deps`, `runtime`) – każdy kolejny build jest znacznie szybszy nawet przy zmianie kodu źródłowego.
