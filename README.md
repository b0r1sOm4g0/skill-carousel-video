<p align="center">
  <a href="https://skill-carousel-video.jonashm.com/">
    <img src="assets/social-preview.png" alt="Skill Carousel Video — Structured carousels (4:5) & short-video scripts" width="100%">
  </a>
</p>

<h1 align="center">🎬 Skill Carousel Video</h1>

<p align="center">
  <strong>Transforma uma ideia bruta, nota ou link em carrossel (4:5) com quantos slides tu quiser e roteiro de vídeo curto (30–45s) — sem enrolação e sem dado inventado.</strong>
</p>

<p align="center">
  <a href="https://skill-carousel-video.jonashm.com/"><img src="https://img.shields.io/badge/Página%20oficial-skill--carousel--video.jonashm.com-a855f7?style=flat-square" alt="Página oficial"></a>
  <img src="https://img.shields.io/badge/Padrão-SKILL.md-f59e0b?style=flat-square" alt="SKILL.md">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Licença-MIT-eab308?style=flat-square" alt="Licença MIT"></a>
  <a href="https://github.com/b0r1sOm4g0/skill-carousel-video/stargazers"><img src="https://img.shields.io/github/stars/b0r1sOm4g0/skill-carousel-video?style=flat-square&color=f59e0b" alt="GitHub stars"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-bem--vindos-22c55e?style=flat-square" alt="PRs bem-vindos"></a>
</p>

<p align="center">
  ⭐ <strong>Curtiu a skill?</strong> <a href="https://github.com/b0r1sOm4g0/skill-carousel-video">Deixa uma estrela aqui no repositório</a> — ajuda muito o projeto a chegar em mais criadores e devs!<br>
  🏆 <strong>Curtiu? <a href="https://mamaevireidev.com.br/?p=skill-carousel-video">Vota no ranking do mamãe virei dev</a></strong> — é só abrir a ficha e curtir, sem cadastro.<br>
  🌐 <a href="https://skill-carousel-video.jonashm.com/">Página do projeto</a> · 🤝 <a href="#-como-contribuir">Contribuir</a> · ☕ <a href="#-apoie-o-projeto">Apoiar (Pix ou USDT)</a> · 🇺🇸 <a href="#-english-summary">English</a>
</p>

---

## 🎯 O que essa skill faz

Uma skill **agnóstica de marca** para agentes de IA (**Claude Code, Codex, Antigravity, Cursor** e outros compatíveis com `SKILL.md`) saírem de uma anotação solta ou link direto para conteúdo estruturado e pronto para produzir:

- **📱 Carrossel 4:5 (1080×1350) com quantos slides tu pedir:** cada slide já vem numerado (`Slide X/N`) com papel, manchete curta para celular, corpo enxuto (~35 palavras), direção visual, legenda e nota de revisão.
- **🎥 Roteiro de vídeo curto vertical (30–45s — Reels, Shorts, TikTok):** tabela por bloco de tempo (`0–3s`, `3–10s`, `10–28s`, `28–36s`, `36–42s`) com fala natural (~130–160 palavras/min), texto curto de apoio na tela (5–7 palavras) e direção visual.
- **🧭 Zero dado inventado:** separa o que foi testado do que foi observado ou proposto, usa datas exatas em vez de "ontem/essa semana" e marca qualquer lacuna como `[PREENCHER COM DADO REAL]`.
- **🎨 Funciona com qualquer nicho, tom e identidade:** tu define voz (`tu` ou `você`, formal ou direto), idioma, público e CTA único.

---

## 🔢 Quantos slides no carrossel?

Tu manda no pedido e a skill se adapta sem repetir ponto:

| O que tu pede | O que a skill entrega |
| :--- | :--- |
| *"com 7 slides"* | Exatamente **7 slides**, distribuindo capa, contexto, prova, detalhamento, aplicação e CTA. |
| *"entre 5 e 10 slides"* | O **menor número** dentro da faixa que comporta o material com uma ideia por slide — e explica por quê. |
| Não especifica | Escolhe automaticamente entre **5 e 10 slides** conforme a densidade do conteúdo. |

Se o material for curto demais pro número que tu pediu, ela avisa logo no começo qual tamanho menor o texto aguenta sozinho e sinaliza na nota de revisão o que completou com contexto geral. Resultado, case ou preço teu ela **nunca inventa**.

---

## ⚡ Como usar em 1 minuto

### Opção 1 — Passar o link direto pro teu agente
Cola no teu agente (**Claude Code, Codex, Antigravity, Cursor**):

> Leia `SKILL.md` deste repositório (`https://github.com/b0r1sOm4g0/skill-carousel-video`) e salve como skill local no meu ambiente (ou use direto para montar um carrossel e um roteiro sobre `<seu tema>`).

### Opção 2 — Clonar na tua pasta de skills
```bash
git clone https://github.com/b0r1sOm4g0/skill-carousel-video.git
```

Copia [`SKILL.md`](SKILL.md) para a pasta de skills do teu agente preferido.

### Exemplos de prompt prontos
- *"Use `skill-carousel-video` para transformar esta nota em um carrossel com 7 slides para Instagram. Público: donos de clínicas. Tom: direto, usando 'tu'. CTA: comentar CHECKLIST."*
- *"Use `skill-carousel-video` para montar um carrossel entre 5 e 10 slides sobre este artigo: `<link>`."*
- *"Use `skill-carousel-video` para criar um roteiro de 35 segundos explicando como automatizar relatórios semanais com IA, sem inventar números."*

---

## 📂 Arquivos do repositório

| Arquivo | Descrição |
| :--- | :--- |
| [`SKILL.md`](SKILL.md) | Instruções completas da skill (fluxo de brief, regras de veracidade, carrossel, roteiro e auto-checagem). |
| [`examples/exemplo-carrossel-6-slides.md`](examples/exemplo-carrossel-6-slides.md) | Exemplo ilustrativo completo de carrossel (6 slides + legenda). |
| [`examples/exemplo-roteiro-video-40s.md`](examples/exemplo-roteiro-video-40s.md) | Exemplo ilustrativo completo de roteiro vertical (~38s em tabela de beats). |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Guia prático para mandar novos exemplos, estruturas ou melhorias. |
| [`LICENSE`](LICENSE) | Licença MIT — livre para usar, adaptar e redistribuir. |

---

## 🤝 Como contribuir

Tem uma melhoria de estrutura, um exemplo novo (ex.: carrossel de 10 slides para LinkedIn, roteiro técnico em inglês) ou encontrou algo que dá pra deixar mais afiado? **PRs e sugestões são super bem-vindos!**

1. **Dá um Fork** neste repositório e cria uma branch (`git checkout -b feat/exemplo-linkedin-8-slides`).
2. **Faz teu ajuste** respeitando as regras de clareza, 1 ideia por slide/beat e zero métrica inventada.
3. **Testa no teu agente** com uma nota ou link real para conferir a legibilidade no celular.
4. **Abre um Pull Request** explicando o ganho da mudança.

Prefere só sugerir uma ideia? [Abre uma Issue](https://github.com/b0r1sOm4g0/skill-carousel-video/issues/new/choose). Detalhes completos em [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

## ⭐ Curtiu? Deixa uma estrela!

Se essa skill te ajudou a sair do rascunho pro carrossel ou roteiro pronto sem parecer texto genérico de IA, **deixa uma ⭐ estrela no topo da página** — ajuda demais o projeto!

---

## ☕ Apoie o projeto

O **Skill Carousel Video** é 100% gratuito e código aberto (MIT). Se ele te poupou horas de roteiro, tu pode contribuir com qualquer valor via **Pix** ou **USDT**:

<table>
  <tr>
    <td align="center"><strong>Pix</strong><br><br><img src="assets/pix-qr.png" alt="QR code do Pix — pix@jonashm.com" width="180"><br><br><code>pix@jonashm.com</code></td>
    <td align="center"><strong>USDT · rede Solana</strong><br><br><img src="assets/usdt-solana-qr.png" alt="QR code do endereço USDT na rede Solana" width="180"><br><br><code>8oxbot…zzFgUe</code></td>
  </tr>
</table>

**Pix copia e cola:**
```text
00020126370014br.gov.bcb.pix0115pix@jonashm.com5204000053039865802BR5910Jonas Melo6009SAO PAULO62070503***630494F8
```

**USDT (rede Solana):**
```text
8oxbottkuQHwvgp4Jp2KchnwMVVwFXcHLZhL4hzzFgUe
```
Usa só a rede Solana: por outra rede, o valor pode se perder.

- 🌐 Mais projetos e consultoria: [jonashm.com](https://jonashm.com)
- 🧰 Packs e ferramentas prontas: [wisetools.gumroad.com](https://wisetools.gumroad.com)

---

## 🇺🇸 English summary

**Brand-agnostic, MIT-licensed agent skill** for **Claude Code, Codex, Antigravity, Cursor**, and any `SKILL.md`-compatible agent. Turns a raw idea, note, or source link into a **4:5 carousel** (exact slide count or range, one idea per slide, mobile-readable copy, visual cues, caption, review note) and/or a **30–45s vertical video script** (timed beat table with spoken lines, on-screen text, and visual cues) — with strict anti-fabrication rules (`[PREENCHER COM DADO REAL]` placeholders instead of invented stats).

- 🌐 Landing page: [PT](https://skill-carousel-video.jonashm.com/pt/) · [EN](https://skill-carousel-video.jonashm.com/en/) · [ES](https://skill-carousel-video.jonashm.com/es/)
- 🤝 Contributions & new examples welcome — see [`CONTRIBUTING.md`](CONTRIBUTING.md) or [open an issue](https://github.com/b0r1sOm4g0/skill-carousel-video/issues).
- ⭐ If this saved you writing time, please **star the repo**!
