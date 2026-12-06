# Fiona umetnička radionica

Sajt za ručno pravljen nakit od recikliranog papira i majice sa folijom: **[fiona.rs](https://fiona.rs)**.
Poručivanje ide preko DM-a na Instagramu [@nakitodpapira](https://www.instagram.com/nakitodpapira/).

## Struktura

```
front/                  ceo sajt (statički HTML i CSS), ovaj folder ide na server
├── index.html          početna strana (nakit, majice, kako poručiti, kontakt)
├── 404.html            strana za nepostojeću adresu
├── css/style.css       izgled
├── fonts/              Barlow Condensed (lokalno, bez Google Fonts)
├── img/                logo, favicon, slika za deljenje linka (pregled.jpg)
├── slike/              fotografije proizvoda: nakit-1…8.jpg, majica-1…8.jpg
├── .htaccess           https + bez www, keširanje, 404
├── robots.txt
└── sitemap.xml
.github/workflows/deploy-front.yml   automatska objava na Loopiu
```

## Kako se menja sajt

1. Napravi branch od `main` (npr. `nove-slike`).
2. Izmeni fajlove u `front/`. Lokalno samo otvori `front/index.html` u browseru.
3. Otvori pull request ka `main` i spoji ga.
4. Posle spajanja GitHub Actions sam šalje `front/` na Loopiu, za minut-dva je izmena na fiona.rs.

### Nova fotografija

- Slika ide u `front/slike/`, najbolje do 900 px po dužoj strani (JPG).
- U `index.html` kopiraj jedan `<figure>` iz galerije i promeni ime fajla, `alt` i natpis.

### Cene

Majice: od 1.500 din (u `index.html`, `<p class="cena">`). Cena nakita se ne piše na sajtu, dogovara se u DM-u.

## Objava (Loopia)

Na GitHubu: **Settings → Secrets and variables → Actions** treba da postoje tajne:

| Tajna          | Vrednost                      |
|----------------|-------------------------------|
| `FTP_SERVER`   | `ftpcluster.loopia.se`        |
| `FTP_USERNAME` | FTP nalog za fiona.rs         |
| `FTP_PASSWORD` | lozinka tog FTP naloga        |

Fajlovi idu u `fiona.rs/public_html/`. Ako je folder drugačiji, dodaj promenljivu `FTP_DIR`.
Pri objavi se `?v=dev` u HTML-u menja kratkim hešom commita, da browseri povuku nove CSS i slike.
