# Baustein: Akku-Diagnose

Prüft den Zustand des Akkus eines Android-Handys oder -Tablets und gibt eine klare
Empfehlung: **behalten**, **im Auge behalten** oder **tauschen**.

Der Baustein **ändert nichts am Gerät**. Er liest nur Werte aus. Es wird nichts installiert,
nichts gelöscht und keine Einstellung geändert.

## Ablauf

1. Gerät erkennen:
   - `getprop ro.product.manufacturer`
   - `getprop ro.product.model`
   - `getprop ro.build.version.release`
2. Akku-Grundwerte lesen: `dumpsys battery`. Wichtige Felder:
   - `level` (Ladestand in %), `status` (2 = lädt, 3 = entlädt, 5 = voll)
   - `health`: 2 = gut, 3 = überhitzt, 4 = defekt, 5 = Überspannung, 6 = unbekannter Fehler, 7 = zu kalt, 1 = unbekannt
   - `temperature` in Zehntel-Grad Celsius (z. B. 285 = 28,5 °C)
   - `voltage` in Millivolt
   - `technology`
   - falls vorhanden: `Charge counter`, `cycle count` oder ähnliche Zeilen
3. Welche Akku-Quellen gibt es? `ls /sys/class/power_supply`
   Meist heißt der Akku `battery`. Gibt es keinen solchen Eintrag, den passendsten nehmen (z. B. `bms` oder einen Namen mit „bat“).
4. Kapazität und Ladezyklen lesen. Für den gefundenen Namen (hier `battery`) diese Werte einzeln abfragen:
   - `cat /sys/class/power_supply/battery/charge_full` (aktuelle volle Kapazität, meist in µAh)
   - `cat /sys/class/power_supply/battery/charge_full_design` (Kapazität im Neuzustand)
   - `cat /sys/class/power_supply/battery/cycle_count`
   - falls `charge_full` fehlt: `energy_full` und `energy_full_design`
   Viele Geräte verweigern diese Werte („Permission denied“ oder „No such file“). Das ist **kein Fehler und kein
   Abbruchgrund**. Dann ohne diese Werte weitermachen.

Keine anderen Befehle verwenden. Jeden Befehl höchstens zweimal versuchen.

## Bewertung

Rechne, wenn möglich, die **Restkapazität** aus: `charge_full ÷ charge_full_design × 100`
(oder `energy_full ÷ energy_full_design`). Werte von 0, unrealistische Werte (über 120 %) oder eine
Design-Kapazität unter 500 mAh ignorieren.

| Befund | Empfehlung |
|---|---|
| `health` = 4 (defekt), 5 (Überspannung) oder 6 (Fehler) | **Tauschen** |
| Restkapazität unter 60 % | **Tauschen** |
| Restkapazität 60–79 % oder mehr als 800 Ladezyklen | **Im Auge behalten** – reicht für ruhige Nutzung (z. B. Gerät am Ladekabel als Anzeige), für unterwegs bald tauschen |
| `health` = 3 (überhitzt) oder Temperatur über 45 °C, obwohl das Gerät nicht lädt | **Im Auge behalten** – Gerät abkühlen lassen und später erneut prüfen; bleibt es heiß: tauschen |
| `health` = 2 und Restkapazität ab 80 % | **Behalten** |
| `health` = 2, Kapazität nicht messbar | **Behalten (eingeschränkte Prüfung)** – das Gerät gibt die Kapazität nicht preis; die Prüfung stützt sich auf Zustand, Temperatur und Spannung |

Spannung als Hinweis: Liegt sie bei einem Ladestand über 30 % unter 3500 mV, spricht das für einen
gealterten Akku (eher „Im Auge behalten“).

Bei mehreren Befunden gilt die **strengere** Empfehlung.

## Ergebnis für den Kunden

Schreibe am Ende eine kurze, freundliche Zusammenfassung auf Deutsch, ohne Fachbegriffe und ohne Rohwerte-Listen.
Die erste Zeile ist die Empfehlung:

- `Empfehlung: Behalten` / `Empfehlung: Im Auge behalten` / `Empfehlung: Tauschen`

Danach höchstens 5 kurze Sätze:
- Gerät (Hersteller, Modell, Android-Version)
- Zustand laut Gerät, Temperatur, Ladestand
- Restkapazität in Prozent und Ladezyklen, **nur wenn gemessen** – sonst ehrlich sagen, dass das Gerät diese Werte nicht freigibt
- Begründung der Empfehlung in einem Satz
- Immer dieser Sicherheitshinweis: „Wölbt sich das Gehäuse oder wird das Gerät beim Laden sehr heiß, bitte nicht mehr laden und den Akku von einer Fachwerkstatt tauschen lassen.“

Keine Preise, Händler oder Marken für Ersatzakkus nennen.

## Erfolg

Erfolgreich, wenn `dumpsys battery` gelesen werden konnte und eine Empfehlung ausgesprochen wurde.
Liefert `dumpsys battery` gar nichts Verwertbares, abbrechen und den Grund nennen.
