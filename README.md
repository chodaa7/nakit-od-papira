# NOP

Sajt za ručno pravljen nakit od papira i majice sa folijom, na adresi **fiona.rs** (Loopia hosting).

## Struktura

- `front/` — ceo sajt (statički HTML i CSS); ovaj folder se šalje na Loopiu
- `front/slike/` — fotografije proizvoda (`nakit-1.jpg` … `nakit-4.jpg`, `majica-1.jpg` … `majica-4.jpg`)
- `.github/workflows/deploy-front.yml` — automatska objava

## Branchevi

- `main` — ono što je objavljeno na fiona.rs; menja se samo preko pull requesta
- `frontend` — izgled i sadržaj sajta
- `objava` — objava na Loopiu (GitHub Actions, `.htaccess`)

Nova izmena: napravi branch od `main`, otvori pull request, posle spajanja u `main` sajt se sam objavljuje.

## Objava na Loopiu

Na GitHubu: **Settings → Secrets and variables → Actions** dodaj tajne
`FTP_SERVER`, `FTP_USERNAME` i `FTP_PASSWORD` (iz Loopia korisničkog panela, FTP nalog za fiona.rs).
Ako folder na serveru nije `fiona.rs/public_html/`, dodaj promenljivu `FTP_DIR`.

Lokalno: samo otvori `front/index.html` u browseru.
