
# PasteIt

Aplikacja webowa podobna do [pastebin.com](https://pastebin.com), jednak zamiast wklejania tekstu umożliwia przesyłanie i udostępnianie **plików oraz folderów**. Użytkownik wrzuca pliki na stronę i otrzymuje krótki, unikalny link, którym może podzielić się z innymi.

---

## Funkcjonalności

- Tworzenie nowego „stasha" (przestrzeni na pliki) jednym kliknięciem
- Otwieranie istniejącego stasha przez wpisanie kodu
- Przesyłanie plików (wiele naraz) oraz folderów (bez wcześniejszego kompresowania)
- Pobieranie plików i folderów (jako ZIP)
- Tworzenie nowych folderów bezpośrednio w przeglądarce
- Usuwanie i zmiana nazw plików oraz folderów
- Zmiana kategorii pliku (TEXT / IMAGE / OTHER)
- Podgląd plików tekstowych i obrazów bezpośrednio w przeglądarce
- Ustawienie daty wygaśnięcia stasha (domyślnie 24 godziny)
- Możliwość przedłużenia czasu ważności stasha
- Tryb tylko do odczytu (read-only) — nieodwracalne zablokowanie edycji
- Alfabetyczne sortowanie plików i folderów w każdym katalogu

---

## Architektura projektu

```
PasteIt2/
├── backend/        # Serwer Java Spring Boot
├── frontend/       # Aplikacja React + Vite
└── docker-compose.yml
```

Backend i frontend to dwie niezależne aplikacje, które komunikują się przez HTTP (REST API).

---

## Backend

# Backend
1. Kontrakt znajduje się w `backend/src/main/java/com/pdwww/pasteit/resources/statis/openapi.yaml`. Jest to opis każdego endpointu, udostępnionego przez backend.
2. Żeby uruchomić aplikację, należy uruchomić kontener dockera - Wpisz `docker compose up --build`.
   Uruchomi się serwis, który jest dostępny pod adresem `localhost:8080`. Możesz też zobaczyć ładne UI z endpointami: `localhost:8080/scalar.html`.
3. Kiedy będziesz pobierał nową wersję backendu - musisz usunać stare dane, ponieważ prawdopodobnie nie będą kompatybilne z nową wersją. Wpisz `docker compose down -v`. Potem możesz uruchomić jak w 2.
4. Docker kontener jest bardzo bezpieczny - możesz nie przejmować się, że serwis zniszczy jakieś twoje pliki lub zrobi coś złego.


### Technologie

- **Java 21**
- **Spring Boot 4** (Tomcat, Spring Web)
- **Gradle** — narzędzie do budowania projektu
- **Docker** — konteneryzacja serwera

### Uruchomienie

Backend uruchamiany jest przez Docker. Nie wymaga lokalnej instalacji Javy ani Gradle.

```bash
cd PasteIt2
docker compose up --build
```

Serwer dostępny pod adresem: `http://localhost:8080`

Interaktywna dokumentacja API (Scalar UI): `http://localhost:8080/scalar.html`

Aby zatrzymać i usunąć dane:
```bash
docker compose down -v
```

### Struktura danych

Każdy stash to folder na serwerze o nazwie równej kodowi (np. `aB3xK7qZ`). Struktura folderów na dysku odpowiada 1:1 temu, co widzi użytkownik. Metadane (data wygaśnięcia, flaga read-only, kategorie plików) przechowywane są w osobnym pliku JSON.

### Endpointy API

| Metoda | Endpoint | Opis |
|--------|----------|------|
| `POST` | `/api/v1/new` | Tworzy nowy stash, zwraca kod |
| `GET` | `/api/v1/view/{code}` | Zwraca drzewo plików i metadane |
| `POST` | `/api/v1/upload/{code}` | Przesyła plik lub folder (ZIP) |
| `GET` | `/api/v1/download/{code}` | Pobiera plik lub folder jako ZIP |
| `DELETE` | `/api/v1/delete/{code}` | Usuwa plik lub folder |
| `POST` | `/api/v1/rename/{code}` | Zmienia nazwę/ścieżkę pliku lub folderu |
| `POST` | `/api/v1/new-folder/{code}` | Tworzy nowy pusty folder |
| `POST` | `/api/v1/make-readonly/{code}` | Blokuje edycję stasha (nieodwracalne) |
| `POST` | `/api/v1/prolong/{code}` | Przedłuża datę wygaśnięcia |
| `POST` | `/api/v1/update-category/{code}` | Zmienia kategorię pliku |

---

## Frontend

### Technologie

- **React 18** — biblioteka UI
- **Vite 5** — bundler i serwer deweloperski
- **React Router v6** — routing po stronie klienta (SPA)
- **CSS Modules** — izolowane style per komponent
- **JSZip** — kompresja folderów do ZIP po stronie przeglądarki przed wysłaniem
- **DM Sans + DM Mono** — fonty (Google Fonts)

### Uruchomienie

```bash
cd PasteIt2/frontend
npm install
npm run dev
```

Aplikacja dostępna pod adresem: `http://localhost:3000`

### Struktura

```
frontend/src/
├── api/
│   └── index.js          # Wszystkie wywołania HTTP do backendu
├── hooks/
│   └── useStash.js       # Hook zarządzający stanem stasha
├── pages/
│   ├── HomePage.jsx      # Strona główna (/)
│   └── StashPage.jsx     # Widok stasha (/:code)
└── components/
    ├── StashHeader.jsx   # Pasek z datą ważności i akcjami
    ├── FileTree.jsx      # Rekurencyjne drzewo plików
    └── FilePreview.jsx   # Modal podglądu pliku (tekst/obraz)
```

### Routing

| Ścieżka | Opis |
|---------|------|
| `/` | Strona główna — tworzenie nowego stasha lub otwieranie istniejącego |
| `/:code` | Widok stasha o danym kodzie |

---

## Połączenie frontend ↔ backend

Frontend i backend działają na różnych portach (`3000` i `8080`). Aby uniknąć problemów z CORS, Vite w trybie deweloperskim pełni rolę **proxy** — wszystkie zapytania zaczynające się od `/api` są automatycznie przekazywane do `localhost:8080`.

Konfiguracja w `vite.config.js`:

```js
server: {
  proxy: {
    '/api': {
      target: 'http://localhost:8080',
      changeOrigin: true,
    },
  },
}
```

Dzięki temu frontend wysyła zapytania na `/api/v1/...` (bez podawania hosta), a Vite przekazuje je do backendu. Frontend nie zna bezpośrednio adresu backendu — cała logika komunikacji sieciowej jest zamknięta w pliku `src/api/index.js`.

### Przepływ danych

```
Użytkownik wykonuje akcję (np. usuwa plik)
        ↓
Komponent wywołuje funkcję z api/index.js
        ↓
fetch() → Vite proxy → Spring Boot (localhost:8080)
        ↓
Backend zwraca odpowiedź JSON lub blob
        ↓
Hook useStash odświeża widok (GET /view/{code})
        ↓
React rerenderuje drzewo plików
```

---

## Wymagania

| Narzędzie | Wersja |
|-----------|--------|
| Docker Desktop | najnowsza |
| Node.js | 18+ |
| npm | 9+ |

---

## Szybki start

```bash
# 1. Uruchom backend
cd PasteIt2
docker compose up --build

# 2. W nowym terminalu uruchom frontend
cd PasteIt2/frontend
npm install
npm run dev

# 3. Otwórz przeglądarkę
# http://localhost:3000
```

