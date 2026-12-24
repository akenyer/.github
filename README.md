<picture>
  <img alt="A Kenyér – Több mint egy pékség..." src="https://raw.githubusercontent.com/akenyer/.github/main/profile/assets/banner.svg" width="100%">
</picture>

<h1 align="center">.github</h1>

<div align="center">

**Az A Kenyér szervezet nyilvános profilja és közös beállításai.**<br>
Innen jön a profiloldal, a biztonsági irányelv és a pull request sablon<br>
a szervezet minden repójához.

[![Profile](https://github.com/akenyer/.github/actions/workflows/profile.yml/badge.svg?branch=main)](https://github.com/akenyer/.github/actions/workflows/profile.yml)

<kbd>Python</kbd>
<kbd>SVG</kbd>
<kbd>GitHub Actions</kbd>

</div>

<br>

## ✦ Mi van benne

| Fájl | Szerep |
| --- | --- |
| `profile/README.md` | A szervezet nyilvános profiloldala (github.com/akenyer). |
| `profile/content.json` | A profil szövegei; a README-t és a képeket a `scripts/profile.py` generálja belőle és a repók metaadataiból. |
| `profile/assets/`, `scripts/profile.py` | A profil képei és az őket naponta újrarajzoló generátor (a `Profile` workflow futtatja; részletek az `AGENTS.md`-ben). |
| `AGENTS.md` | A repó felépítése, parancsai és szabályai. |
| `SECURITY.md` | Biztonsági irányelvek és a sérülékenységek bejelentése. |
| `pull_request_template.md` | Pull request sablon a belső változásokhoz. |
| `CODEOWNERS` | Ennek a repónak a felelősei. |
| `LICENSE` | Zárt forráskód, minden jog fenntartva. |

## ✦ Hogyan működik

**Alapértelmezett fájlok.** A `SECURITY.md` és a `pull_request_template.md` közös: a GitHub minden olyan repóban ezeket használja, amelynek nincs saját példánya. Ha egy repónak egyedi szabály kell, tegye a saját fájlját a gyökerébe vagy a `.github/` mappájába.

**Zárt fejlesztés.** A szervezet nem fogad külső hozzájárulást és issue-t: az issue-k minden repóban ki vannak kapcsolva, és ebben a repóban pull requestet csak a közreműködők nyithatnak. Biztonsági hibát a `SECURITY.md` szerint, privátban lehet jelezni.

**Nyilvános repó.** A repó nyilvános, mert a GitHub csak nyilvános `.github` repóból veszi az alapértelmezett fájlokat. Ezért ne kerüljön bele belső információ: szervernév, IP-cím, titok.

<br>

<div align="center">

<sub>Az <a href="https://github.com/akenyer">A Kenyér</a> saját fejlesztése · Zárt forráskódú, minden jog fenntartva: <a href="LICENSE">LICENSE</a></sub>

</div>
