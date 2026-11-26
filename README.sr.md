# Pametno navodnjavanje sa merenjem vlage na 3 dubine

[English](README.md) | **Srpski**

Prototip meri vlažnost zemljišta na tri dubine. Na osnovu tih merenja sam pali i gasi pumpu ili ventil preko releja. Podaci i upravljanje su dostupni na dashboardu.

> Status: rana faza, projekat je u razvoju. Okruženje za firmware i tehnologije za dashboard još nisu izabrani.

---

## Sadržaj

1. [Arhitektura](#1-arhitektura)
2. [Hardver i postavka u laboratoriji](#2-hardver-i-postavka-u-laboratoriji)
3. [Logika upravljanja](#3-logika-upravljanja)
4. [Struktura repozitorijuma](#4-struktura-repozitorijuma)
5. [Tim](#5-tim)
6. [Način rada](#6-način-rada)

---

## 1. Arhitektura

```
 [3x senzora vlage]          [DHT22 (opciono)]
             \                      /
              \                    /
               +----> ESP32 <-----+
                        |
          +-------------+--------------+
          |                            |
     Relej modul                  Wi-Fi / MQTT
          |                            |
  Pumpa / solenoid ventil     MQTT broker (Mosquitto)
  (odvojeno napajanje)                 |
                              Backend + dashboard
```

| Sloj | Komponenta |
|---|---|
| **Senzori** | 3 kapacitivna senzora vlage (plitko, srednje, duboko). Po želji DHT22 za temperaturu i vlažnost vazduha. |
| **Kontroler** | ESP32 čita senzore, izvršava logiku i šalje podatke preko Wi-Fi mreže. |
| **Aktuator** | Relej modul pali malu pumpu od 5–12 V ili solenoid ventil. Napajanje pumpe ide odvojeno od ESP32. |
| **Komunikacija** | MQTT preko Mosquitto brokera. |
| **Backend i prikaz** | *Još nije izabrano.* Prikazuje grafike po dubinama, status pumpe i ručno uključivanje. |

### Moguće tehnologije (još nije odlučeno)

| Opcija | Komponente | Napomena |
|---|---|---|
| A | Node-RED + InfluxDB + Grafana | Fleksibilno i modularno, svaki deo radi jedan posao. |
| B | ThingsBoard (Community Edition) | Gotova IoT platforma sa ugrađenim dashboardima i upravljanjem uređajima. |

Sve navedene opcije su besplatne i otvorenog koda.

---

## 2. Hardver i postavka u laboratoriji

### Položaj senzora

| Sloj | Laboratorija (saksija ili cev, ~30 cm) | Polje (otprilike) |
|---|---|---|
| Plitki | ~5 cm | ~10 cm |
| Srednji (zona korena) | ~15 cm | ~30 cm |
| Duboki | ~25 cm | ~60 cm |

### Napomene za povezivanje

- Senzore spojite na **ADC1 pinove (GPIO 32–39)**. **ADC2 ne radi kad je Wi-Fi uključen.**
- Koristite **relej sa optokaplerom**.
- Ako upravljate ventilom, dodajte **flyback diodu**.
- Opciono: **senzor protoka (YF-S201)**, da merite koliko je vode potrošeno.

---

## 3. Logika upravljanja

Ovo je srž projekta.

### Kalibracija
Za svaki senzor zabeležite sirovu vrednost u **suvoj zemlji** i u **potpuno natopljenoj**, pa vrednosti preračunajte u **procente** (0–100%).

### Pravila uključivanja i isključivanja

| Događaj | Uslov |
|---|---|
| **Pumpa UKLJUČENA** | Srednji sloj (zona korena) padne ispod **donjeg praga**, npr. **35%** |
| **Pumpa ISKLJUČENA** | Srednji sloj dostigne **gornji prag**, npr. **60%**, **ili** **duboki sloj počne da raste** |

- Rast u dubokom sloju znači da voda prolazi ispod korena i da se troši bez koristi.
- **Histerezis** između dva praga sprečava da se pumpa stalno pali i gasi.

### Navodnjavanje u impulsima
Npr. **20–30 s vode, pa 2–3 min pauze**. Voda sporo prodire kroz zemlju, pa bez pauza senzori kasne i zemljište se prelije.

### Zaštita
- **Maksimalno trajanje** navodnjavanja.
- **Režim kad senzor otkaže:** ako je očitavanje nemoguće (0 ili maksimum), **pumpa se gasi**.

### Plitki sloj
Plitki sloj služi kao **rano upozorenje**. Zgodan je i za **poređenje** sa sistemom koji radi samo sa jednim senzorom.

---

## 4. Struktura repozitorijuma

```
firmware/   Kod za ESP32 (senzori, kalibracija, logika upravljanja)
backend/    MQTT broker, čuvanje podataka i podešavanje dashboarda
hardware/   Šeme povezivanja, raspored pinova, fotografije postavke
docs/       Podaci kalibracije, merenja, izveštaji
```

> Folderi se dodaju kad počne rad na svakom delu.

---

## 5. Tim

| Ime | GitHub | Uloga |
|---|---|---|
| | | |
| | | |
| | | |
| | | |

---

## 6. Način rada

- Ne radi se direktno na `main` grani. Za svaku funkcionalnost napravite novu granu (npr. `feature/sensor-calibration`) i otvorite **pull request**.
- Bar jedan član tima pregleda pull request pre spajanja.
- Zadaci se prate kroz **GitHub Issues** i projektnu tablu.
