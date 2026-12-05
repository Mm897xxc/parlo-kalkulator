# eShopper – mjerenje za oglase (upute za programera)

Cilj: (1) pristanak na kolačiće pokriva i oglase, (2) Meta pixel se učitava tek nakon pristanka, (3) svaki klik na trgovinu (`/go/...`) šalje se u GA4 i Metu.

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
const META_PIXEL_ID = 'UPISATI_ID'; // iz Meta Events Managera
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
