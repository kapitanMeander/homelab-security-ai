# Start: 10/34 na pierwszym teście

**Data:** [DATA PUBLIKACJI]  
**Status:** punkt startowy, przed pierwszym eksperymentem

Chcę pracować w IT, najchętniej przy sieciach i bezpieczeństwie. Zanim zacząłem budować domowy lab, sprawdziłem, co naprawdę umiem: 17 pytań z odpowiedziami bez pomocy.

## Wynik

| Obszar | Punkty |
|---|---|
| Cyberbezpieczeństwo | 6/8 |
| Linux, Python, Git | 2/8 |
| AI | 2/8 |
| Sieci | 0/8 |
| Zadanie łączone | 0/2 |
| **Razem** | **10/34** |

Klucze SSH, brute force i SQL injection poszły dobrze. Na sieciach poległem całkowicie, a bez nich trudno zrozumieć, skąd w ogóle biorą się ataki i jak je zauważyć. Dlatego od nich zaczynam.

## Trzy błędy, od których zaczynam

**1. Podsieć /26.** Nie wiedziałem, ile mieści hostów. Poprawna odpowiedź to 62, a adresy `192.168.1.10/26` i `192.168.1.70/26` są w różnych sieciach: pierwsza kończy się na `.63`, druga zaczyna od `.64`.

**2. Działa `ping 8.8.8.8`, nie działa `ping google.com`.** Nie wiedziałem, co podejrzewać. To typowy objaw problemu z DNS: połączenie jest, ale nazwa nie zamienia się na adres IP.

**3. Detektor z 99% accuracy.** Napisałem, że jest dobry. Jeśli ataki to 1% ruchu, model, który zawsze mówi „normalny ruch”, też ma 99%, a nie wykrywa niczego.

## Czym będę pracować

- 2 × Raspberry Pi 5 (8 GB): zaczynam od jednego, drugie dołączy przy budowie routera
- zwykły, niezarządzalny switch
- laptop z Linuxem, 24 GB RAM

## Co dalej

1. Styczeń i pierwsza połowa lutego: Linux i sieci.
2. Do końca marca: zabezpieczanie serwera, wykrywanie ataków, podstawy helpdesku.
3. Kwiecień: AI w bezpieczeństwie.

Szczegóły są w [planie](../ROADMAP.md). Pod koniec kwietnia powtórzę ten sam test i pokażę oba wyniki obok siebie.

**Następny krok:** system na pierwszym Raspberry Pi i logowanie kluczem SSH.
