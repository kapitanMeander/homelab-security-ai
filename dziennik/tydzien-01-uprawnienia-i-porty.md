# Kto przeczyta plik 640 i kto zobaczy mój serwer?

**Data eksperymentu:** 26.12.2026  
**Czas:** około 40 minut na eksperymenty, dużo więcej na uruchomienie sieci  
**Sprzęt:** Raspberry Pi 5 (8 GB), switch, laptop z Linuxem  
**Status:** zakończone

W skrócie:

- Plik z prawami `640` czyta właściciel i grupa, zmienia tylko właściciel, a reszta nie ma dostępu.
- Serwer uruchomiony na `127.0.0.1` działa, ale z innego komputera nie da się z nim połączyć.
- Najwięcej czasu zajęło mi coś, czego nie było w planie: konflikt adresów IP.

## Lab

```mermaid
flowchart LR
  R["Router"] --- S["Switch"]
  S --- L["Laptop"]
  S --- P["Raspberry Pi (pi1)"]
```

## Zanim zacząłem: konflikt IP

Po podłączeniu switcha nie mogłem połączyć się przez niego z siecią. Sprawdzałem po kolei, co zawodzi: kabel, Raspberry Pi, switch czy router. Okazało się, że switch i router pośredni miały ten sam adres IP. Zmieniłem adres switcha i wszystko ruszyło.

## Eksperyment 1: plik z prawami 640

Przed testem nie wiedziałem, kto przeczyta taki plik. Utworzyłem go więc na Raspberry Pi i próbowałem otworzyć jako trzy różne osoby. Obcego zagrał systemowy użytkownik `nobody`, którego potem dopuściłem do pliku przez grupę.

| Kto | Prawa | Odczyt | Zapis |
|---|---|---|---|
| Właściciel | `6` | ✅ | ✅ |
| Grupa | `4` | ✅ | ❌ |
| Pozostali | `0` | ❌ | nie sprawdzałem |

![Test praw 640 w terminalu Raspberry Pi](img/01-uprawnienia-640.png)

Każda cyfra dotyczy kogoś innego: pierwsza właściciela, druga grupy, trzecia pozostałych. `6` to odczyt i zapis, `4` sam odczyt, `0` brak uprawnień.

Na koniec zmieniłem prawa na `600`. Użytkownik `nobody` dalej należał do grupy pliku, a mimo to stracił dostęp:

```console
pi1$ chmod 600 /tmp/test640.txt
pi1$ sudo -u nobody cat /tmp/test640.txt
cat: /tmp/test640.txt: Permission denied
```

## Eksperyment 2: 127.0.0.1 kontra 0.0.0.0

Na Raspberry Pi uruchomiłem dwa razy ten sam prosty serwer, za każdym razem z innym adresem nasłuchiwania. Z laptopa sprawdzałem, czy odpowiada.

```bash
python3 -m http.server 8000 --bind 127.0.0.1   # próba 1
python3 -m http.server 8000 --bind 0.0.0.0     # próba 2
```

| Adres nasłuchiwania | Wynik z laptopa |
|---|---|
| `127.0.0.1` | ❌ `Couldn't connect to server` |
| `0.0.0.0` | ✅ `200 OK` |

![Nieudane i udane połączenie z laptopa](img/01-curl-przed-i-po.png)

Z serwerem na `127.0.0.1` połączy się tylko urządzenie, na którym on działa. `0.0.0.0` oznacza „słuchaj na wszystkich interfejsach”, więc dostęp mają też inne urządzenia w sieci.

Potem znalazłem serwer po numerze portu i zatrzymałem go:

![Wynik ss -tulpn przed i po zatrzymaniu serwera](img/01-ss-i-kill.png)

`ss -tulpn` pokazał program (`python3`), jego PID i adres, na którym słucha. Po `kill` port zniknął z listy, a laptop znowu nie mógł się połączyć.

## Co mnie zaskoczyło

Najbardziej drugi eksperyment: jak łatwo urządzenia w jednej sieci mogą się ze sobą komunikować i jak dużo o działających usługach mówi jedno polecenie `ss -tulpn`.

## Drobne potknięcia

- `cat/tmp/test640.txt` bez spacji: system szukał programu o takiej nazwie.
- `rm tmp/test640.txt` bez pierwszego `/`: ścieżka względna zamiast bezwzględnej, więc pliku nie było.

## Wnioski

1. Prawa do pliku lepiej sprawdzić jako inny użytkownik, niż zgadywać z cyfr.
2. Usługa potrzebna tylko lokalnie powinna słuchać na `127.0.0.1`.
3. Gdy sieć nie działa, sprawdzam elementy po kolei, a na liście mam już konflikt adresów IP.

**Następny krok:** logowanie na Raspberry Pi kluczem SSH zamiast hasłem.
