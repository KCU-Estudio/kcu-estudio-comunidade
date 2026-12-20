<div align="center"><a name="readme-top"></a>

<img src=".github/capa-en.png" alt="KCU Estúdio Community" width="100%">

# KCU Estúdio Comunidade

**Create video styles for KCU Estúdio, with credit to your name.**

**English** · [Português (Portugal)](README.pt-PT.md)

[▶️ YouTube](https://www.youtube.com/@KCUuLab) · [💬 Discord](https://discord.gg/PB48nVT9Ze) · [🎬 KCU Estúdio](https://whop.com/kcu-estudio-8e1c/) · [💡 Ideas](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)

[![][licenca]](LICENSE) [![][commit]](https://github.com/KCU-Estudio/kcu-estudio-comunidade/commits) [![][discord]][discord-link] [![][youtube]][youtube-link] [![][instagram]][instagram-link]

</div>

<details>
<summary><kbd>Contents</kbd></summary>

- [🧩 What it is](#-what-it-is)
- [✨ What a style looks like](#-what-a-style-looks-like)
- [📨 Submit a style](#-submit-a-style)
- [🛡️ Security](#️-security)
- [🔒 What stays closed](#-what-stays-closed)
- [❓ Questions](#-questions)
- [💬 Community](#-community)
- [📜 Licence](#-licence)

</details>

> **6-week pilot (9 Dec 2026 – 20 Jan 2027).** We are opening a small part of KCU Estúdio to the community to see if it works. The rest of the app stays closed. See [PILOTO.md](PILOTO.md).

## 🧩 What it is

KCU Estúdio makes videos with AI. Each video follows a **style**: a text recipe that says what it should look like (shapes, colours, lettering, movement, light).

Here you can **write new styles**. The best ones go into KCU Estúdio, with your name in the credits.

Accepted styles appear in the Studio under **Dark › Estilos** (Styles), marked «Comunidade» (Community) and with your name. Before one goes in, the Studio checks each one again.

## ✨ What a style looks like

A small JSON file, with text only. Example ([`estilos/recorte-de-papel.json`](estilos/recorte-de-papel.json)):

```json
{
  "id": "recorte-de-papel",
  "nome": "Recorte de papel",
  "desc": "Camadas de papel colorido recortado, com sombras suaves entre elas, como um teatro de papel.",
  "receita": "Style: layered paper cut-out. Every shape is a flat piece of matte coloured paper...",
  "paleta": ["#f4e9d8", "#e8b4a0", "#c96f53", "#6a8caf", "#2f3e46"],
  "autor": "KCUuLAB",
  "licenca": "MIT"
}
```

The rules for each field are in [`formatos/estilo-video.schema.json`](formatos/estilo-video.schema.json).

## 📨 Submit a style

| Way | Who it is for |
|---|---|
| **[The «Novo estilo de vídeo» (New video style) form](../../issues/new?template=novo-estilo.yml)** | Everyone, no Git needed |
| In the Studio itself, under «Partilhar com a comunidade» (Share with the community) | People who already use KCU Estúdio: only the options go, never your brand or your videos |
| Pull request with `estilos/o-teu-id.json` | People who use Git (sign with `git commit -s`) |

Before you submit, read [CONTRIBUTING.md](CONTRIBUTING.md): it says what we accept and what happens to the rights to what you send.

## 🛡️ Security

Styles end up in an AI model, so the [validator](ferramentas/validar.py) automatically rejects:

- links and addresses;
- code, HTML and commands;
- sentences that try to give orders to the AI;
- extra fields, texts that are too short or too long.

It runs by itself on every pull request (GitHub Actions) and I review everything by hand before accepting.

<div align="right">

[![][voltar]](#readme-top)

</div>

## 🔒 What stays closed

The KCU Estúdio code, the skills and recipes of the paid studios and the packs are **not** here and will not be in this pilot.

## ❓ Questions

<details>
<summary><b>Do I get anything for contributing?</b></summary>

Credit: your username goes in the [credits](CREDITOS.md) and on the style's page. There is no payment.

</details>

<details>
<summary><b>Can I use my style somewhere else?</b></summary>

Yes. The text stays yours and is published under MIT.

</details>

<details>
<summary><b>How long does a reply take?</b></summary>

I review up to 5 contributions per week, in order of arrival.

</details>

## 💬 Community

| | |
|---|---|
| 💬 **[KCU Estúdio Discord](https://discord.gg/PB48nVT9Ze)** | Chat, ask questions and get private help by ticket. |
| 💡 **[Ideas on GitHub](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)** | Suggest improvements: the good ones go in, with your name. |
| ▶️ **[KCU Lab on YouTube](https://www.youtube.com/@KCUuLab)** | Full videos, from start to finish, with no cuts. |

## 📜 Licence

[MIT](LICENSE): you can use, change and share everything, also for commercial purposes, as long as you keep the authorship notice.

**Brand and images:** the KCU name, the logos and the images belong to KCU Lab, all rights reserved. See [MARCA.md](MARCA.md).

<div align="right">

[![][voltar]](#readme-top)

</div>

[voltar]: https://img.shields.io/badge/VOLTAR_AO_TOPO-151515?style=flat-square&labelColor=black
[discord]: https://img.shields.io/badge/Discord-community-5865F2?style=flat-square&labelColor=black&logo=discord&logoColor=white
[discord-link]: https://discord.gg/PB48nVT9Ze
[instagram]: https://img.shields.io/badge/Instagram-kcuu.lab-E4405F?style=flat-square&labelColor=black&logo=instagram&logoColor=white
[instagram-link]: https://www.instagram.com/kcuu.lab/
[youtube]: https://img.shields.io/badge/YouTube-KCU_Lab-FF0000?style=flat-square&labelColor=black&logo=youtube&logoColor=white
[youtube-link]: https://www.youtube.com/@KCUuLab
[loja]: https://img.shields.io/badge/Loja-Whop-FA4616?style=flat-square&labelColor=black
[loja-link]: https://whop.com/kcu-services/
[licenca]: https://img.shields.io/badge/licence-MIT-E2B04A?style=flat-square&labelColor=black
[commit]: https://img.shields.io/github/last-commit/KCU-Estudio/kcu-estudio-comunidade?style=flat-square&labelColor=black&color=E2B04A&label=updated
