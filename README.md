# arkadia_cal

Rozszerzenie do przeglądarki (Chrome i Firefox): kalendarz **Imperium** i **Ishtar** dla oficjalnego klienta [arkadia.rpg.pl](https://arkadia.rpg.pl).

## Instalacja (Chrome)

1. Pobierz [arkadia_cal.zip](https://isithunzi000.github.io/www-arkadia_cal/arkadia_cal.zip)
2. Rozpakuj ZIP — powstanie folder `arkadia_cal`
3. Chrome: `chrome://extensions/` → włącz **Tryb deweloperski** → **Wczytaj rozpakowany** → wskaż folder `arkadia_cal`

## Aktualizacja (Chrome)

Rozszerzenie samo sprawdza dostępność nowej wersji i wyświetla powiadomienie.

1. Pobierz nowy [arkadia_cal.zip](https://isithunzi000.github.io/www-arkadia_cal/arkadia_cal.zip)
2. Rozpakuj do **tego samego folderu** `arkadia_cal` (nadpisz pliki)
3. Chrome: `chrome://extensions/` → kliknij **↺** na rozszerzeniu arkadia_cal

## Firefox

1. Pobierz [arkadia_cal.xpi](https://github.com/Isithunzi000/www-arkadia_cal/releases/latest/download/arkadia_cal.xpi) — zawsze najnowsza wersja
2. Firefox: `about:addons` (Ctrl+Shift+A) → koło zębate ⚙ → **Zainstaluj dodatek z pliku…** → wskaż pobrany XPI
3. Zatwierdź instalację — dodatek jest podpisany, działa bez trybu dewelopera

Wymagania: **Firefox 128 lub nowszy**.

### Aktualizacja (Firefox)

Całkowicie automatyczna — co jakiś czas Firefox sprawdza `updates.json` na GitHub Pages i sam pobiera oraz instaluje nową wersję. Nic nie trzeba pobierać ani klikać; nową wersję widać na liście `about:addons`.

## Użycie

| Komenda | Opis |
|---|---|
| `/imperium` | Kalendarz Imperium |
| `/imperium help` | Pomoc Imperium |
| `/imperium reset` | Czyści zapamiętaną datę Imperium |
| `/ishtar` | Kalendarz Ishtar |
| `/ishtar help` | Pomoc Ishtar |
| `/ishtar reset` | Czyści zapamiętaną datę Ishtar |

### Co pokazuje

**Imperium** (`/imperium`):
- Najbliższy nów i pełnia Mannslieba z datami RL
- Najbliższe wydarzenie sezonowe
- Hexentag, Hexennacht, Geheimnisnacht
- Inne święta interkalarne

**Ishtar** (`/ishtar`):
- Belleteyn i Saovine (główne święta magiczne)
- Święta astronomiczne (Midinvaerne, Birke, Midaete, Velen)
- Imbaelk, Lammas
- Pełnia księżyca (okno 2 dni)
- Festyn w Eysenlaan (2 najbliższe wystąpienia)

### Techniczne

- Logika kalendarza 1:1 z pluginami Dargoth (imperium_cal, ishtar_cal)
- Data zapisuje się w localStorage przy odczycie z komendy `/imperium` lub `/ishtar` i przeżywa restart przeglądarki; odnawia się też pasywnie z każdej poprawnej odpowiedzi serwera na `czas` (bez raportu i bez ukrywania linii)
- Gdy odczyt `czas` się nie powiedzie albo postać jest w innej domenie, plugin liczy z zapisanej daty (i mówi o tym), a gdy jej nie ma — wyświetla komunikat

## Dla maintainera

Źródła leżą w `src/arkadia_cal/` (`cal.js` + `manifest.json`) — są bajtowo identyczne z zawartością najnowszego zipa w `releases/` (pilnuje tego test `src-spojnosc` w repo arkadia-dargoth-testy).

Nowa wersja: edytuj źródła w `src/arkadia_cal/`, potem `python3 scripts/make_release_zip.py src X.Y.Z` → **jeden commit** ze zmianą w `src/` i nowym zipem w `releases/` → push. Workflow Pages sam buduje `dist/` i `index.json` — odpala się wyłącznie przy zmianie `releases/*.zip` (push `src/`, README czy skryptów go nie rusza). Build jest deterministyczny: te same źródła = identyczny SHA-256 zipa.
