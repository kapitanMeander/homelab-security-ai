# Homelab: sieci, bezpieczeństwo, AI

Domowe laboratorium, w którym uczę się sieci, obrony systemów i użycia AI w bezpieczeństwie. Co tydzień opisuję jeden eksperyment: co założyłem, co zrobiłem i co wyszło, także gdy nie wyszło.

## Lab

Układ docelowy:

```mermaid
flowchart LR
  L["Laptop Linux: testy ataków, SIEM, AI"] -- Wi-Fi --> D["Domowy router"]
  D -- Wi-Fi --> P1["Pi 1: router, zapora, IDS"]
  P1 -- eth0 --> S["Switch"]
  S --> P2["Pi 2: serwer, cel testów"]
```

- 2 × Raspberry Pi 5 (8 GB): na start pracuje jedno, drugie dołącza przy budowie routera
- Laptop z Linuxem, 24 GB RAM
- Niezarządzalny switch

## Punkt startowy (grudzień 2026)

Test diagnostyczny: **10/34**. Najsłabiej sieci (0/8), najlepiej cyberbezpieczeństwo (6/8). Ten sam test powtórzę pod koniec kwietnia 2027.

## Dziennik

Plan jest w [ROADMAP.md](ROADMAP.md).

| Tydzień | Wpis | Najważniejszy wniosek |
|---|---|---|
| Start | [10/34 na pierwszym teście](dziennik/tydzien-00-start.md) | Najpierw sieci, potem reszta |

## Zasady

- Testuję ataki wyłącznie na własnych urządzeniach, w odizolowanej sieci lab.
- Data wpisu to dzień jego publikacji. Datę eksperymentu podaję w treści.
