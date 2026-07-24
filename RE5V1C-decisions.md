# Sonoff RE5V1C — ESPHome Firmware Project Context

## Project goals & priority

Sonoff RE5V1C je ESP8266/ESP8285 relay modul. Primarni use-case je 
**Homey Pro integracija** — kontrola releja iz flow-ova, monitoring statusa.
Web UI postoji ali sluzi samo za debug (logovi, IP, RSSI). Sve kompleksnije
automatizacije se piso u Homey-u.

Drugi uredjaji u portfoliju (i njihovi prioriteti):
- Sonoff RE5V1C × N → Homey priority
- APC Smart UPS → Homey priority  
- Mitar-heating-pad → web UI/app priority (kompleksnije capabilities)
- Smart Irrigation → web UI/app priority

## Problemi otkriveni u istrazivanju

### Problem 1: Encryption key + ESP8266 + moderni WiFi ruteri
Postoji poznat bug (github.com/esp8266/Arduino/issues/7965): ESP8266 sa
aktiviranim API encryption-om gubi sposobnost da pronadje SSID na WiFi 6
(802.11ax) i nekim WiFi 5 (802.11n) ruterima. Simptom: kompajl prolazi,
flash radi, ali nakon reboot-a uredjaj ne moze naci mrezu. Bez encryption-a
sve radi.

**Workaround:** force ESP8266 u 802.11g mod preko `WiFi.setPhyMode(WIFI_PHY_MODE_11G)`
u on_boot priority 300 (prije WiFi inicijalizacije).

### Problem 2: Homey "ESPhome" (Baldhor) app je out-of-support
- Developer Baldhor je 16. avgusta 2023. zvanicno najavio kraj podrske
- App nije kompatibilan sa ESPHome 2025.10+ (breaking change u
  underlying biblioteci `@2colors/esphome-native-api`)
- 1500+ aktivnih korisnika ali Baldhor vise ne koristi Homey
- Encryption key u app-u radi samo na ESPHome ≤ 2025.9

### Problem 3: API password je deprecated
- ESPHome 2025.10.0 dodao warning
- ESPHome 2026.1.0 **potpuno uklonio password support iz API-ja**
- Migracija na encryption key je obavezna

## Strategic decision (trade-off)

| Opcija | Plus | Minus |
|---|---|---|
| Stari Baldhor app + ESPHome ≤ 2025.9 | Dosadasnja navika | Dead end — drugi projekti zahtijevaju 2026.x; verzije se razilaze |
| **ESPHome Controller (Ugur) + ESPHome 2026.3.1** | Aktivno odrzavan, encryption key, jedinstvena verzija za sve | Driver-based — ne vidi sve capabilities; treba mapiranje |

**Odluka:** ESPHome Controller (Ugur) + ESPHome 2026.3.1. RE5V1C ima
minimalan capability spektar (1× relay, par diagnostic senzora) — Switch
driver pokriva sve sto treba.

## Test environment

- ESPHome: **2026.4.5** (build mašina; config pisan protiv 2026.3.1+ baseline-a)
- Python: **3.13.13** (zvanicno podrzan; Python 3.14 eksplicitno zabranjen u ESPHome 2025.10)
- Homey app: **ESPHome Controller** (Ugur Benek), driver: **Switch**
- Status (2026-07-24): **migracija zavrsena na sva tri uredjaja** (01, 02, 03) — v10.1
  potvrdjen i validan config za sve, OTA upload uspjesan na 02 i 03, svi vidjeni
  u Homey-ju preko ESPHome Controller-a sa Noise encryption-om aktivnim.

## Project file structure

```
esphome-projects/
├── secrets.yaml                  ← SVI secret-ovi za sve uredjaje
├── sonoff-re5v1c-01.yaml         ← v10.1 firmware
├── sonoff-re5v1c-02.yaml         ← v10.1 firmware
├── sonoff-re5v1c-03.yaml         ← v10.1 firmware
├── apc-ups-01.yaml
├── .gitignore                    ← iskljucuje secrets.yaml
└── RE5V1C-decisions.md           ← ovaj dokument
```

## v10.1 Firmware key changes

**1. API password → encryption key (Noise protocol)**
```yaml
api:
  reboot_timeout: 0s
  encryption:
    key: !secret api_encryption_key_re5v1c_01
```

**2. WIFI_PHY_MODE_11G workaround (priority 300 on_boot)**
```yaml
esphome:
  on_boot:
    - priority: 300  # prije WiFi init
      then:
        - lambda: |-
            WiFi.setPhyMode(WIFI_PHY_MODE_11G);
    - priority: -100  # postojeca boot logika
      then:
        # ... ostatak ...
```

**3. OTA password ostaje (nije deprecated), ali u secrets.yaml**
```yaml
ota:
  - platform: esphome
    password: !secret ota_password_re5v1c
```

**4. Power save mode normalizovan (`none` → `NONE`)**
ESPHome 2026.3.1 ima fix za power_save_mode mapping bug. Uppercase je canonical.

## secrets.yaml — konvencija i sadrzaj

**Per-device naming** za encryption key-eve (security best practice — ako jedan
device bude kompromitovan, ostali ostaju zasticeni):

```yaml
# API encryption keys (per device)
api_encryption_key_re5v1c_01: "44-CHAR-BASE64-KEY="
api_encryption_key_re5v1c_02: "44-CHAR-BASE64-KEY="
api_encryption_key_apc_ups_01: "44-CHAR-BASE64-KEY="

# OTA passwords (shared per device family)
ota_password_re5v1c: "RE5V1C-OTA-migtiJ"

# WiFi credentials (opciono — trenutno koristim captive portal)
# wifi_ssid: "..."
# wifi_password: "..."
```

**Lokacija:** ESPHome trazi `secrets.yaml` u istom direktorijumu kao
device YAML, ili u parent direktorijumu.

**Generisanje encryption key-a:**
```bash
openssl rand -base64 32
```
Output je 44 karaktera (32 bajta base64 + zavrsni `=`). Isti key se unosi
u Homey ESPHome Controller prilikom dodavanja uredjaja.

## .gitignore — obavezno

```gitignore
# ESPHome secrets - NEVER commit!
secrets.yaml
secrets.local.yaml

# ESPHome build artifacts
.esphome/
build/
*.bin
```

Optional: commit `secrets.example.yaml` kao template sa placeholder
vrijednostima da kolaboratori znaju strukturu.

## Migration plan: v9 → v10.1

1. Generisi encryption key (`openssl rand -base64 32`) i ubaci u `secrets.yaml`
   pod `api_encryption_key_re5v1c_0N`
2. Ubaci OTA password u `secrets.yaml` pod `ota_password_re5v1c`
   (isti kao u v9 firmveru — `RE5V1C-OTA-migtiJ`)
3. Provjeri da `.gitignore` iskljucuje `secrets.yaml`
4. Kompajluj firmware (`esphome compile`)
5. Flashuj **preko OTA** (`esphome upload --device <ip>`, OTA password isti
   kao v9 — prolazi normalno)
6. Sacekaj reboot — uredjaj se moze naci brzo na istoj IP (kao 02, 03) ili
   moze zatraziti WiFi ponovo preko `Sonoff-Recovery-0N` AP-a ako flash
   format promjena to izazove (jednokratno)
7. U Homey-ju ukloni stari device (Baldhor app)
8. Deinstaliraj Baldhor "ESPhome" app sa Homey-ja
9. Instaliraj "ESPHome Controller" (Ugur Benek)
10. Add device → Switch driver → IP, port 6053, encryption key

**Status (2026-07-24):** koraci 1-10 zavrseni za sva tri uredjaja (01, 02, 03).
- 01: kompajliran/flashovan 2026-05-08
- 02: OTA-ovan 2026-07-24 preko `192.168.50.35`, potvrdjen log (Noise
  encryption: YES, ESPHome 2026.4.5), verifikovan u Homey-ju
- 03: OTA-ovan 2026-07-24 preko `192.168.50.25`, verifikovan u Homey-ju

## Verifikacija nakon flash-a

- LED ponasanje: connecting fast blink → connected steady ON
- Relay toggle radi sa fizickog tastera (short press)
- Web UI dostupan na `http://<device-ip>` — log streaming
- Captive portal radi ako WiFi padne (`Sonoff-Recovery-01` SSID)
- Factory reset: 5s+ press → 6 LED blink-ova → reset
- Homey vidi: Relay (switch), WiFi RSSI, Uptime, IP, SSID
- Power loss test: stanje releja se vraca (`relay_last_state` u flash-u)

## Troubleshooting

**Kompajl error: "Secret 'X' not defined"**  
→ secrets.yaml ne postoji ili nema tacan key naziv. Provjeri lokaciju i imena.

**Kompajl prolazi ali uredjaj se ne konektuje na WiFi nakon reboot-a**  
→ Provjeri serial log — `WiFi.setPhyMode` log line se javi vrlo rano i potvrdjuje
da je workaround aktivan. Ako ga nema, priority 300 lambda nije izvrsen.

**Homey ne vidi uredjaj nakon dodavanja**  
→ Provjeri da je port 6053, encryption key tacno 44 karaktera (sa `=`),
i da firewall ne blokira komunikaciju.

**OTA upload ne uspijeva**  
→ OTA password u secrets.yaml mora biti identicno isti kao prethodno
flashovan firmware. Ako si ga zaboravio, fizicki flash sa serijskim adapterom je jedini izlaz.

## Strategija za ostale projekte

| Uredjaj | Prioritet | Strategija |
|---|---|---|
| Sonoff RE5V1C × N | Homey | ESPHome 2026.3.1 + ESPHome Controller (Switch driver) |
| APC Smart UPS | Homey | Isto kao RE5V1C |
| Mitar-heating-pad | web UI/app | Razmotri Home Assistant umjesto Homey-ja, ili full ESPHome dashboard |
| Smart Irrigation | web UI/app | Isto — bogatiji frontend potreban |

Sve uredjaje drzimo na **istoj ESPHome verziji** (latest stable) — nema
fragmentacije po verzijama.

## Reference

- ESPHome 2025.10.0 changelog (password deprecation roadmap)
- ESPHome 2025.6.0/2025.8.0/2026.3.x changelogs (Python verzije, fixes)
- GitHub issue Baldhor/Homey-ESPhome-Enhanced #105 (ESPHome 2025.10+ incompatibility)
- ESPHome issue #5494 (RE5V1C + WiFi + encryption problem)
- ESP8266 Arduino issue #7965 (802.11n bug)
- Homey ESPHome Controller app docs (homey.app/en-us/app/com.ugrbnk.esphome)
- npm @2colors/esphome-native-api (underlying lib biblioteka)
