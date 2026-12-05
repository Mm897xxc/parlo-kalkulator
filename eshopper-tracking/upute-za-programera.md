# eShopper – mjerenje za oglase (upute za programera)

Cilj: (1) pristanak na kolačiće pokriva i oglase, (2) Meta pixel se učitava tek nakon pristanka, (3) svaki klik na trgovinu (`/go/...`) šalje se u GA4 i Metu.

**Meta Pixel ID** poslan je zasebno mailom – upisati ga u `META_PIXEL_ID` (ili u env varijablu).

Stanje sada (iz bundlea): GA4 `G-901GJH6QGC`, consent default `analytics_storage: granted`, `ad_*: denied`; `update` mijenja samo `analytics_storage`. Meta pixela nema. Klik na `/go/` ne šalje event.

## 1. Pristanak

Kad korisnik prihvati ili odbije, umjesto sadašnjeg `update` samo za analitiku:

```js
function eshopperConsent(granted) {
  const v = granted ? 'granted' : 'denied';
  window.gtag?.('consent', 'update', {
    analytics_storage: v,
    ad_storage: v,
    ad_user_data: v,
    ad_personalization: v,
  });
  if (granted) loadMetaPixel();
}
```

- Isto pozvati pri učitavanju stranice ako je u `localStorage` (`eshopper-consent`) već spremljeno `granted`.
- Tekst bannera dopuniti: „…koristimo kolačiće za analitiku i oglašavanje (Google, Meta).“ Gumbi: **Prihvaćam** / **Odbijam**.

## 2. Meta pixel (učitava se samo nakon pristanka)

```js
const META_PIXEL_ID = 'UPISATI_ID'; // Pixel ID poslan mailom (Mislav)
let metaLoaded = false;

function loadMetaPixel() {
  if (metaLoaded) return;
  metaLoaded = true;
  !function(f,b,e,v,n,t,s){if(f.fbq)return;n=f.fbq=function(){n.callMethod?
  n.callMethod.apply(n,arguments):n.queue.push(arguments)};if(!f._fbq)f._fbq=n;
  n.push=n;n.loaded=!0;n.version='2.0';n.queue=[];t=b.createElement(e);t.async=!0;
  t.src=v;s=b.getElementsByTagName(e)[0];s.parentNode.insertBefore(t,s)}(window,
  document,'script','https://connect.facebook.net/en_US/fbevents.js');
  fbq('init', META_PIXEL_ID);
  fbq('track', 'PageView');
}
```

SPA: na svaku promjenu rute (React Router, `useEffect` na `location`) pozvati `window.fbq?.('track', 'PageView')`. GA4 već prati rute, ne dirati.

Na stranici proizvoda (kad se učita proizvod):

```js
window.fbq?.('track', 'ViewContent', {
  content_ids: [product.id],
  content_type: 'product',
  content_name: product.title,
  value: product.min_price,
  currency: 'EUR',
});
```

## 3. Klik na trgovinu

Jedan globalni listener (radi za sve linkove `/go/{trgovina}/{ponuda}`):

```js
document.addEventListener('click', (e) => {
  const a = e.target.closest?.('a[href^="/go/"]');
  if (!a) return;
  const [, , trgovina, ponuda] = new URL(a.href, location.origin).pathname.split('/');
  window.gtag?.('event', 'klik_na_trgovinu', {
    trgovina,
    ponuda,
    stranica: location.pathname,
    transport_type: 'beacon',
  });
  window.fbq?.('track', 'Lead', { content_name: trgovina });
}, true);
```

## Provjera

1. Otvori eshopper.hr u pregledniku, prihvati kolačiće.
2. GA4 → Admin → DebugView (ili Realtime): klik na ponudu mora pokazati `klik_na_trgovinu` s parametrom `trgovina`.
3. Meta Events Manager → pixel → Test events: `PageView`, `ViewContent`, `Lead`.
4. Odbij kolačiće u novom prozoru: `connect.facebook.net` se ne smije učitati (Network tab).

---

# Faza B – prodaje i provizije natrag u Google Ads i Metu

Ne blokira pokretanje oglasa. Mreže: **Awin, Tradedoubler, Dognet, CJ** (ostale mreže zasad samo klikovi).

## B1. Spremanje izvora posjeta (frontend)

`gclid` i `fbclid` dolaze na **landing stranicu**, ne na `/go/`. Zato:

- Pri učitavanju bilo koje stranice, ako URL ima `gclid`, `gbraid`, `wbraid` ili `fbclid` **i** korisnik je dao pristanak za oglase → spremi u first-party kolačić `esh_src` (90 dana): `{gclid, gbraid, wbraid, fbclid, ts}`.
- `fbc` = vrijednost kolačića `_fbc` (postavlja ga pixel); ako ga nema, a ima `fbclid`: `fb.1.{ts_ms}.{fbclid}`.

## B2. `/go/` – zapis klika

Za svaki klik:

1. Generiraj `click_id` (kratki, npr. 12 znakova base36 – mreže ograničavaju duljinu i znakove; samo `[a-z0-9]`).
2. Spremi u tablicu `clicks`: `click_id, ts, product_id, offer_id, trgovina, mreza, gclid, gbraid, wbraid, fbc, fbp, consent_ads (bool), user_agent, ip_hash`.
3. Dodaj `click_id` u affiliate link:

| Mreža | Parametar |
|---|---|
| Awin | `clickref={click_id}` |
| Tradedoubler | `epi={click_id}` |
| CJ | `sid={click_id}` |
| Dognet | parametar za vlastitu oznaku (subid) – provjeriti naziv u Dognet sučelju / dokumentaciji |

Provjeri na jednom testnom kliku po mreži da se oznaka pojavi u izvještaju mreže.

## B3. Dnevni uvoz transakcija

Skripta (cron, 1× dnevno, zadnjih 30 dana – statusi se mijenjaju):

- **Awin:** Publisher API `GET /publishers/{publisherId}/transactions/` (API token iz Awin sučelja), polje `clickRefs.clickRef`, iznos `commissionAmount`, status `commissionStatus`.
- **CJ:** Commission Detail API (GraphQL, personal access token), polje `shopperId` = naš `sid`.
- **Tradedoubler:** Publisher API, izvještaj transakcija, polje `epi`.
- **Dognet:** API ili CSV izvoz transakcija s poljem subid.

Točne endpointe i autentikaciju provjeriti u dokumentaciji svake mreže. API ključeve čuvati u env varijablama, ne u kodu.

Spremi u `sales`: `network, transaction_id (unique), click_id, commission_eur, status (pending/approved/declined), sale_ts, updated_ts`.

## B4. Slanje u Google Ads i Metu

Samo za prodaje čiji klik ima `consent_ads = true`.

- **Google Ads – offline konverzije** (Google Ads API `UploadClickConversions`, ili Data Manager / zakazani upload):
  - konverzijska akcija `Prodaja (affiliate)`, kategorija Purchase
  - `gclid` (ili `gbraid`/`wbraid`), `conversion_date_time` = vrijeme prodaje, `conversion_value` = provizija u EUR, `order_id` = transaction_id (sprječava duplikate)
  - `consent.ad_user_data = GRANTED`
  - prihvaća konverzije do 90 dana nakon klika
  - odbijene (declined) prodaje: retraction/adjustment
- **Meta – Conversions API:**
  - događaj `Purchase`, `event_time` = vrijeme prodaje, `value` = provizija, `currency: EUR`, `event_id` = transaction_id, `action_source: website`
  - `user_data`: `fbc`, `fbp`, `client_user_agent`
  - Meta prima događaje stare najviše 7 dana → slati samo prodaje unutar tog roka

## B5. Vrijednost klika

`klik_na_trgovinu` u Google Ads uvesti iz GA4 kao konverziju s fiksnom vrijednošću = prosječna zarada po kliku (početno 0,05 €, ažurirati mjesečno). Obje konverzije (klik + prodaja) primarne → strategija Maximize conversion value.
