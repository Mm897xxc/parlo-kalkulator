# eShopper video predložak (Reels/Shorts, 15 s, 1080x1920)

Odobreni predložak (4.12.2026). Koristiti za nove proizvode.

Datoteke:
- reel.html – animacija; funkcija seek(t) crta kadar u sekundi t
- buds.jpg – slika proizvoda (bijela pozadina, ~1200 px)
- logo-dark.svg – logo s podebljanim slovima

Scene: 0–3 s proizvod + "Iste X. N € razlike." | 3–8 s tri trgovine (najskuplja crveno, najjeftinija istaknuta, "Najbolja cijena", brojač uštede) | 8–12 s tražilica s upisom naziva i rezultat "N trgovina · od X €" | 12–15 s završni ekran s logom i gumbom eshopper.hr.

Za novi proizvod promijeniti u reel.html:
1. slika (buds.jpg), naziv (#pname, #res .t), tekst u tražilici (const txt)
2. "Iste slušalice." (#t1) i razliku (#t2)
3. cijene Trgovina 1/2/3 (najskuplja / srednja / najjeftinija), iznos uštede (54.24 u seek), broj trgovina u #res
Cijene uzeti s getparlo API-ja (api.getparlo.io/catalog/products/{id}) na dan izrade.

Varijante: reel.html (Redmi Buds), reel-guma.html (Hankook RS3, komplet od 4, cijene 7.12.2026), reel-parfem.html (Carolina Herrera Good Girl EDP 30 ml, cijene 7.12.2026), reel-cizme.html (Dr. Martens 1460 Smooth, cijene 7.12.2026), reel-laptop.html (Acer Aspire Go 15, cijene 7.12.2026).

Render: Playwright, 30 fps, 450 kadrova (seek(i/30)) → ffmpeg -framerate 30 -c:v libx264 -pix_fmt yuv420p -crf 18 -movflags +faststart. Bez zvuka; glazba se dodaje u Meta Ads Manageru.
