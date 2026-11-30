# eShopper – plan plaćenog oglašavanja (full funnel)

## 0. Prvo pravilo: oglasi se isplate samo ako posjet vrijedi više nego što košta

eShopper zarađuje kad posjetitelj klikne na shop i kupi (affiliate provizija) ili, kasnije, po kliku (CPC od shopova / CSS). Zato prije svakog eura u oglase moraš znati tri broja:

- **Stopa izlaska na shop** = klikovi na shopove / posjeti
- **Zarada po kliku na shop (EPC)** = affiliate zarada / klikovi na shopove (iz Awina, Sovrna itd.)
- **Vrijednost posjeta (RPV)** = stopa izlaska × EPC

**Maksimalna isplativa cijena klika u oglasu ≈ RPV.**
Primjer: ako 40 % posjetitelja klikne na shop, a klik na shop u prosjeku donese 0,15 €, posjet vrijedi 0,06 €. Oglas koji košta 0,20 € po kliku gubi novac, koliko god prometa donio.

Zato je faza 0 mjerenje, a ne kupovanje prometa.

---

## Faza 0 – Temelji (2–3 tjedna, bez budžeta za oglase)

1. **Pristanak na kolačiće (CMP) s Google Consent Mode v2.** U EU bez toga nema remarketinga ni mjerenja na Googleu, a Meta pixel bez pristanka ne smije raditi.
2. **Mjerenje:** GA4 + Google Ads oznaka + Meta pixel (+ Conversions API ako se može).
   - Konverzija br. 1: **klik na shop** (event `izlaz_na_shop` s nazivom shopa i cijenom).
   - Konverzija br. 2: **stvarna prodaja** – uvoz affiliate prodaja (Awin/Sovrn izvještaji ili postback) u Google Ads i Metu s vrijednošću provizije. Tek tada sustavi uče na novcu, a ne na klikovima.
3. **Feed proizvoda eShoppera** (XML/CSV): id, naziv, marka, najniža cijena, broj shopova, slika, URL, EAN. Iz njega se rade svi dinamični oglasi (Google, Meta, Criteo). U feed idu **samo proizvodi sa slikom i barem 2–3 shopa** – oglas za proizvod bez slike ili s jednim shopom ne vrijedi ništa.
4. **Landing stranice:** stranica proizvoda mora odmah pokazati više cijena i gumb na shop. Bez praznih i tankih stranica – Google kod usporednika provjerava daje li stranica stvarnu vrijednost.
5. **UTM na svakom oglasu** i jedan izvještaj (Looker Studio ili tablica): izvor → posjeti → klikovi na shop → zarada → trošak → povrat.

---

## Faza 1 – Test (mjeseci 1–2), mali budžet

Cilj: saznati RPV po kanalu, ne rasti.

| Kanal | Što | Udio budžeta |
|---|---|---|
| Google Search | upiti s namjerom kupnje | ~50 % |
| Meta (FB/IG) | katalog + kratki video | ~30 % |
| Remarketing (Google + Meta) | posjetitelji koji nisu kliknuli na shop | ~20 % |

### Google Search (sredina i dno lijevka)
- **Upiti s modelom:** „[model] cijena“, „[model] najjeftinije“, „[model] usporedba cijena“ – dinamične grupe oglasa iz feeda (Dynamic Search Ads na stranice proizvoda) + ručne kampanje za 50–100 najtraženijih proizvoda.
- **Kategorije:** „usporedba cijena televizora“, „najjeftiniji robot usisavač“, „koji laptop kupiti“ (vodi na članak/kategoriju).
- **Brend:** „eShopper“ – jeftino, štiti ime.
- Negativne ključne riječi od prvog dana: „servis“, „rabljeni“, „njuškalo“, „upute“, „besplatno“, „posao“…

### Meta (vrh i sredina lijevka)
- **Advantage+ katalog oglasi** iz feeda – proizvodi s najvećom razlikom cijena među shopovima. Poruka: „Isti [proizvod], razlika do X € između shopova“.
- **Kratki video (Reels):** 10–15 sekundi, jedan proizvod, tri shopa, tri cijene, razlika. Ne treba produkcija – snimka ekrana + tekst.
- **Sadržaj kao oglas:** Black Friday analiza i članak o sidrenoj cijeni kao promovirani postovi – jeftin doseg i publika za remarketing.

### Remarketing (dno lijevka)
- Google dinamični remarketing (Display/YouTube) i Meta katalog retargeting: posjetitelj vidi baš proizvod koji je gledao, s najnižom cijenom.
- Prozor 7–14 dana, isključi one koji su već kliknuli na shop za taj proizvod.
- Ovo je ono što vidiš od Favija na portalima.

**Pravila gašenja (nakon ~2 tjedna i barem nekoliko stotina klikova po kampanji):**
- RPV kampanje < 50 % CPC-a → ugasi ili promijeni.
- RPV između 50 % i 100 % CPC-a → optimiziraj (upiti, publika, proizvodi).
- RPV > CPC → u Fazi 2 dobiva više novca.

---

## Faza 2 – Skaliranje onog što radi (mjeseci 3–6)

1. **Google Shopping preko CSS-a – najvažniji potez.**
   - Google je 2026. uveo Shopping oglase i CSS program u nove europske zemlje, uključujući Hrvatsku (prema Googleovom popisu partnera; datumi u izvorima se razlikuju – provjeri u Merchant Centeru).
   - Kao CSS, eShopper može vrtjeti Shopping oglase pod svojim imenom koji vode na eShopper, **i** shopovima nuditi da preko eShoppera vrte svoje Shopping oglase (CSS partneri tvrde da shopovi tako izbjegnu Googleovu maržu od ~20 %). To je ujedno i izvor prihoda, ne samo prometa.
   - Uvjet: stranica mora omogućiti pretraživanje i usporedbu proizvoda više trgovaca – eShopper to ispunjava. Prijava ide kroz Google CSS Center / partnera.
2. **Performance Max** s feedom i uvezenim prodajama kao ciljem (tek kad ima dovoljno konverzija, inače troši na krivo).
3. **Bing (Microsoft Ads):** uvezi Google kampanje – mali, ali jeftiniji promet.
4. **Sezonske kampanje** s unaprijed pripremljenim feedom/landingom: siječanjska sniženja, Valentinovo, povratak u školu (kolovoz–rujan), Black Friday (studeni), Božić (prosinac).

---

## Faza 3 – Veliki programatik i native (od ~6. mjeseca, kad promet i RPV to opravdaju)

- **Criteo / RTB House:** dinamični retargeting po cijelom webu i portalima. Rade dobro tek s puno posjetitelja (desetci tisuća mjesečno) jer uče na podacima; uvjete i minimume dogovaraš s njihovim timom, nisu javni.
- **Midas Network** (hrvatska native mreža, 400+ portala u regiji): native oglasi koji vode na članke (Black Friday analiza, vodiči „koji X kupiti“). Dobro za doseg i punjenje remarketing publika.
- **Direktno s portalima** (Index, 24sata, Jutarnji, Net.hr): sponzorirani članak uz Black Friday ili Božić – ima smisla samo s jakom pričom (npr. analiza lažnih popusta).
- **YouTube** (kratki video) za doseg.

---

## Vlastiti kanali (najjeftiniji „remarketing“)

- **Obavijest o padu cijene** (email ili web push) na svakoj stranici proizvoda – vraća posjetitelja bez plaćanja klika.
- **Newsletter** „Stvarni popusti tjedna“ iz podataka o baznim cijenama.
- **eKuponi** – postojeći promet, blokovi već napravljeni.

---

## Pregled lijevka

| Faza lijevka | Cilj | Kanali | Glavni KPI |
|---|---|---|---|
| Vrh (svijest) | da ljudi čuju za eShopper | Meta video, native (Midas), PR, YouTube | cijena po angažiranom posjetu, doseg |
| Sredina (razmatranje) | posjet s namjerom kupnje | Google Search, Shopping/CSS, Meta katalog, Bing | RPV vs CPC, stopa izlaska na shop |
| Dno (odluka) | povratak i klik na shop | dinamični remarketing (Google, Meta, kasnije Criteo/RTB House) | trošak po kliku na shop, ROAS |
| Zadržavanje | da se vrate sami | obavijesti o cijeni, newsletter, eKuponi | povratni posjetitelji, % prometa bez plaćanja |

---

## Kako vidjeti što rade Favi i ostali

- **Google Ads Transparency Center** (adstransparency.google.com) – upiši favi.hr: svi njihovi Google oglasi (Search, Shopping, Display, YouTube) u Hrvatskoj.
- **Meta Ad Library** (facebook.com/ads/library) – svi aktivni FB/IG oglasi bilo koje stranice.
- Na oglasu na portalu klikni ikonu ⓘ / AdChoices – piše koja mreža ga prikazuje (Google, Criteo, RTB House…).

Napomena: pokušao sam iz koda njihovih stranica vidjeti koje oglasne oznake koriste (Favi, Nabava, Jeftinije), ali sve tri stranice blokiraju automatski pristup (Cloudflare), pa to nisam mogao potvrditi.

---

## Prvih 30 dana – konkretno

1. Tjedan 1: CMP + Consent Mode, GA4, Google Ads oznaka, Meta pixel, događaj „klik na shop“.
2. Tjedan 2: feed proizvoda (samo sa slikom i 2+ shopa), Merchant Center račun, provjera CSS uvjeta za Hrvatsku.
3. Tjedan 2–3: uvoz affiliate prodaja (Awin) kao konverzije; izvještaj trošak → zarada po kanalu.
4. Tjedan 3–4: start Faze 1 (Search + Meta katalog + remarketing) s malim dnevnim budžetom.
5. Kraj mjeseca: prvi izračun RPV po kanalu → odluka što ide u Fazu 2.
