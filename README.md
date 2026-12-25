# Bomber Garage

Sito di BomberGarage, officina moto e scooter in Via Umberto Biancamano 34 a Roma. Online su https://bombergarage.it con GitHub Pages (ramo `main`).

Una pagina sola, HTML con stile e script dentro `index.html`. Nessuna libreria, nessuna statistica, nessun cookie. La mappa di Google si carica solo se uno la apre.

## Cosa c'è dentro

- `index.html`: la pagina. Viene generata da script tenuti fuori da qui: le modifiche si fanno lì, poi si ricopia tutto.
- `privacy/`, `404.html`
- `font/`, `foto/`, `hero/`, `reel/`, `recensioni/`, `img/`
- `robots.txt`, `sitemap.xml`, `llms.txt`: per Google e gli assistenti AI
- `CNAME`: il dominio. Non toglierlo, altrimenti il sito torna su github.io.
- `513673...txt`: chiave IndexNow per Bing

## Cose che cambiano da sole

- Aperto o chiuso, con l'ora di Roma. Ferie e festivi sono negli elenchi `CH` e `FERIE` nello script.
- La promo gomme sparisce a mezzanotte del 31 gennaio 2027.

## Attenzione

- `index.html` ha una regola di sicurezza (CSP) con l'impronta degli script. Se si tocca uno script a mano, smette di funzionare: va rigenerata la pagina.
- DNS su Aruba: non toccare i record A, il CNAME `www`, i TXT e gli MX.
- La versione precedente del sito è nel tag `sito-vecchio`.

## Dopo una modifica importante

    curl "https://api.indexnow.org/indexnow?url=https://bombergarage.it/&key=513673f047bcd778397e8d1caff282e7"
