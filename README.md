# Anton Frøkjær-Jensen · Kunstmaler

Hjemmeside for kunstmaler Anton Frøkjær-Jensen fra Sorø.

## Sådan redigerer du

Gå til din hjemmeside og skriv `/admin` efter adressen, fx `https://brugernavn.github.io/anton-hjemmeside/admin/`.
Log ind med din GitHub nøgle (se nedenfor). Her kan du

* tilføje nye værker med billeder, tekst, størrelse og pris
* markere en original som **solgt** eller en plakat som **udsolgt**
* ændre rækkefølgen ved at trække i værkerne
* tilføje udstillinger
* skifte billeder og tekster på forsiden

Når du trykker **Save**, opdaterer GitHub hjemmesiden af sig selv efter 1–2 minutter.

## Filer

| Fil | Indhold |
|---|---|
| `index.html` | Hele hjemmesiden (design og sider) |
| `data/vaerker.json` | Alle værker. Redigeres i `/admin` |
| `data/udstillinger.json` | Udstillinger. Redigeres i `/admin` |
| `data/forside.json` | Billeder og tekster på forsiden. Redigeres i `/admin` |
| `img/` | Billeder |
| `admin/` | Redigeringspanelet (Sveltia CMS) |

## Første gang

1. Ret linjen `repo: BRUGERNAVN/anton-hjemmeside` i `admin/config.yml`, så den passer til dit GitHub brugernavn.
2. Lav en GitHub nøgle: GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token. Vælg kun dette repository og giv **Contents: Read and write**.
3. Gå til `/admin`, vælg **Sign In with Token** og indsæt nøglen.
