```
L03 report
2026-10-23T11:42:33Z
--- plan
Sku    Tier    Region
-----  ------  -------------
F1     Free    Spain Central
--- web app
State    Host                                 HttpsOnly    Runtime
-------  -----------------------------------  -----------  -----------
Running  app-cloudnotes-bb.azurewebsites.net  True         PYTHON|3.12
--- resources
Name
------------------
plan-cloudnotes-BB
app-cloudnotes-BB
--- app settings
Name                                Value
----------------------------------  -----------
APP_ENVIRONMENT                     app-service
SCM_DO_BUILD_DURING_DEPLOYMENT      true
WEBSITE_HTTPLOGGING_RETENTION_DAYS  3
--- health over https
{"backends":{"database":"sqlite","files":"local","reports":"sync","secrets":"environment","telemetry":"off"},"checks":{"database":"ok","files":"ok","queue":"ok","reports":"ok"},"environment":"app-service","instance":"e449523d22eb","requests_handled":2,"started_at":"2026-10-23 09:44:05 UTC","status":"healthy"}

--- http request
301 https://app-cloudnotes-BB.azurewebsites.net/health
--- B1 monthly price
B1=<KOSZT_B1> USD
```
Tabelka:
Oto uzupełniona tabela porównawcza z kroku 14:

| Zadanie | L02: VM (IaaS) | L03: App Service (PaaS) |
| --- | --- | --- |
| **sieć, podsieć, reguły ruchu** | ja: VNet, subnet, NSG | platforma |
| **publiczny adres i DNS** | ja: publiczny IP, brak nazwy DNS | platforma: domena `*.azurewebsites.net` |
| **HTTPS i certyfikat** | brak, tylko HTTP | platforma: automatyczny certyfikat TLS |
| **system operacyjny i jego aktualizacje** | ja | platforma |
| **instalacja Pythona** | ja: `apt-get install` | platforma (wybór runtime `PYTHON:3.12`) |
| **instalacja zależności** | ja: `pip install` na VM | platforma (build Oryx z `requirements.txt`) |
| **uruchomienie serwera aplikacji** | ja: unit `systemd` z Gunicornem | platforma (automatyczny start Gunicorna) |
| **restart aplikacji po awarii procesu** | ja: `Restart=on-failure` | platforma |
| **konfiguracja aplikacji** | linia `Environment=` w unicie | App Settings |
| **logi aplikacji** | `journalctl` po SSH | platforma (stdout / Log stream / API) |
| **dostęp administracyjny** | SSH z kluczem | Azure Portal / CLI / Kudu / SSH w kontenerze |
| **koszt miesięczny przy ciągłym działaniu** | około 13 USD | 0 USD (plan F1) lub około 13 USD (plan B1) |
| **stan aplikacji po restarcie** | znika (`/tmp`) | znika (`/tmp`) |

Pytania:

1. **Płatność i zatrzymanie aplikacji:**
W Azure App Service płaci się za **App Service Plan** (zasoby compute), a nie za samą aplikację. Po wykonaniu polecenia `az webapp stop` koszt płatnego planu (np. B1) jest **nadal naliczany**, ponieważ dedykowane instancje i zarezerwowane zasoby compute wciąż dla nas działają. Aby zatrzymać opłaty, należy usunąć plan lub zmienić jego poziom na bezpłatny F1.


2. **Porównanie IaaS (L02) vs PaaS (L03):**
Na L03 platforma automatycznie wykonała: konfigurację serwera WWW/WSGI (Gunicorn), wystawienie certyfikatu TLS i przekierowanie na HTTPS oraz zbieranie logów ze standardowego wyjścia. W zamian PaaS wprowadza ograniczenia, takie jak brak dostępu do pełnej konfiguracji systemu operacyjnego oraz brak możliwości instalowania własnych pakietów systemowych czy bibliotek poza środowiskiem uruchomieniowym udostępnianym przez platformę.


3. **Paczka ZIP i flaga wdrożeniowa:**
Katalog `.venv` zawiera zależności skompilowane dla lokalnego systemu operacyjnego, dlatego nie wysyłamy go do chmury, gdzie platforma musi zbudować środowisko dla własnego systemu. Ustawienie `SCM_DO_BUILD_DURING_DEPLOYMENT=true` informuje silnik wdrożeniowy (Oryx/Kudu), aby po rozpakowaniu paczki ZIP automatycznie utworzył środowisko wirtualne i zainstalował pakiety z pliku `requirements.txt`.


4. **Zniknięcie notatek po zmianie App Setting:**
Zmiana konfiguracji w App Settings powoduje automatyczny restart kontenera aplikacji, co skutkuje wyczyszczeniem jego lokalnego, tymczasowego systemu plików (w tym katalogu `/tmp`). Baza SQLite w trybie lokalnym zapisywała dane właśnie w tymczasowej pamięci kontenera, przez co reset instancji usunął cały zapisany stan.


5. **Praca na trzech instancjach w trybie lokalnym:**
Użytkownik widziałby niespójne dane w zależności od tego, do której instancji trafiłoby dane żądanie, ponieważ każda instancja posiadałaby własną, niezależną bazę SQLite w katalogu tymczasowym. Dodanie notatki na jednej instancji nie byłoby widoczne przy kolejnym zapytaniu obsłużonym przez inną instancję, a restart dowolnej z nich powodowałby utratę części danych.
