# J&S Cars — importer bezpośredni · nowa strona (paczka do publikacji)

W paczce jest **jeden plik** `index.html` — cała strona z zdjęciami w środku.
Nie potrzebuje bazy, CMS-a ani instalacji. Wystarczy wrzucić na hosting (GitHub Pages).

---

## 1. Publikacja na GitHub Pages (5 minut)

1. Wejdź na GitHub → **New repository** → nazwa np. `jscars-strona` → **Public** → Create.
2. **Add file → Upload files** → przeciągnij `index.html` i plik `CNAME` → Commit.
3. **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)** → Save
4. Poczekaj 1–2 minuty. Strona będzie pod `https://simonsurma.github.io/jscars-strona/`.
5. W **Settings → Pages → Custom domain** wpisz `www.jscars.pl` → Save,
   poczekaj na DNS check, potem zaznacz **Enforce HTTPS**.

## 2. DNS w GoDaddy (domena jscars.pl)

Stan obecny (sprawdzony 30.11.2026):

| Rekord | Wartość |
|---|---|
| NS | ns51 / ns52.domaincontrol.com |
| A `@` | 185.230.63.107 (Wix) |
| CNAME `www` | pointing.wixdns.net (Wix) |
| MX | brak |

Do zmiany, żeby domena pokazywała nową stronę:

| Typ | Nazwa | Wartość |
|---|---|---|
| A | `@` | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (4 rekordy) |
| CNAME | `www` | `simonsurma.github.io` |

Uwaga: po zmianie A/CNAME stara strona Wix przestaje działać — to jest zamiana, nie dodatek.
Rekordów MX nie ruszamy (na domenie i tak ich nie ma).

## 3. Formularze — jak mają wysyłać zgłoszenia

Domyślnie formularze **nie wysyłają maili same**: po kliknięciu „Wyślij” pokazują gotową treść i przyciski
**WhatsApp / Kopiuj / Zadzwoń**. To działa od razu, bez żadnej konfiguracji.

Żeby zgłoszenia przychodziły automatycznie na maila:

1. Załóż darmowe konto na [Formspree](https://formspree.io) (albo podobny endpoint).
2. Otwórz `index.html`, znajdź na początku `<script>` sekcję `var CFG = { … }` i wpisz adres:

```js
var CFG = {
  phone: '+48792030878',
  phoneLabel: '+48 792 030 878',
  email: '',                 // np. 'kontakt@jscars.pl' — doda przycisk „Wyślij e-mailem”
  formEndpoint: ''           // np. 'https://formspree.io/f/abcdwxyz' — automatyczna wysyłka
};
```

Adres e-mail nie został wpisany, bo domena `jscars.pl` nie ma rekordów MX (czyli poczta na tej domenie
najprawdopodobniej nie działa). Jak podasz działający adres — wpisujemy go w `CFG.email`.

## 4. Auta od ręki — jak to działa

Na stronie **nie ma listy aut**. Jest sekcja „Mamy auta na miejscu. Listy nie publikujemy.”
z przyciskiem **„Sprawdź, jakie są dostępne”**: klient klika, strona przewija go do formularza
kontaktowego, w którym temat jest już ustawiony na „Jakie auta są dostępne?”, a wiadomość
wypełniona prośbą o aktualną listę. Wystarczy, że dopisze imię i telefon.

Tak samo działa przycisk w karcie „02 / Od ręki” oraz odnośnik w menu mobilnym.

Zmiana tekstu wiadomości, która wypełnia się po kliknięciu: w `index.html` szukaj frazy
`Proszę o aktualną listę aut dostępnych od ręki`.

## 5. Usługa szukania auta — cena

Na stronie jest sekcja **Usługa szukania auta** z ceną „od 500 zł” i zastrzeżeniem, że kwota zależy
od kategorii i zakresu. Jeśli chcesz zmienić kwotę, szukaj w `index.html` tekstów:
`od 500 zł` (są w hero, w sekcji „Usługa”, w podsumowaniu formularza, w procesie i w FAQ).

## 6. Co jest na stronie

- hero z CTA „Zamów auto” + pasek skrótów „Czego szukasz?” (klik wypełnia formularz)
- dwie ścieżki: **na zamówienie** (główny nacisk) i **od ręki**
- **Auta od ręki** — sekcja bez listy aut, z przyciskiem „Sprawdź, jakie są dostępne” (wypełnia formularz kontaktowy)
- **Ostatnio sprzedane** — galeria aut, które znalazły właściciela
- **Usługa szukania auta** — cennik od 500 zł i zakres
- **Formularz zamówienia auta** — 3 kroki + podsumowanie na żywo + numer zgłoszenia
- **Nowe z Niemiec** — 16 modeli od dealera, klik = zapytanie w formularzu
- **Klasyki**, proces w 4 krokach, opinie, FAQ, kontakt z mapą i formularzem

## 7. Do potwierdzenia przez Szymona

- adres e-mail do formularzy (domena bez MX) — do wpisania w `CFG.email`,
- adres: ul. Klonowa 27/3, 25-553 Kielce (wpisany też w mapie i danych strukturalnych).
