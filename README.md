# BansheNoodle

Plugin na Paper 1.21.11 dodający świat **noodle** (własny wymiar z paczki danych) i komendę `/noodle`.

## Instalacja
1. Pobierz `BansheNoodle.jar` z zakładki **Releases** (lub z **Actions → Build → Artifacts**).
2. Wrzuć do `plugins/` i uruchom serwer.
3. Plugin zapisze paczkę w `world/datapacks/banshe_noodle` — **zrestartuj serwer jeszcze raz**.

## Komendy i uprawnienia
| Komenda | Uprawnienie | Domyślnie | Opis |
|---|---|---|---|
| `/noodle` | `banshels.noodle` | wszyscy | Teleport na świat noodle |
| `/noodle install` | `banshels.noodle.admin` | OP | Ponowny zapis paczki świata |

## Budowanie
Wymagane JDK 21 i Maven:

    mvn clean package

Wynik: `target/BansheNoodle.jar`.
