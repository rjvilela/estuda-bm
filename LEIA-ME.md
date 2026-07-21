# Estuda BM — CTSP 2026 (app instalável)

Seu HTML de estudos virou um **PWA (Progressive Web App)**: um app único que roda no
**desktop e no celular**, dá pra **instalar** (ícone na tela inicial, abre em tela cheia)
e **funciona offline**. Todo o conteúdo e as funcionalidades que você já tinha continuam
iguais — painel, registrar, Pomodoro, revisões, ciclo, flashcards, histórico e backup.

## Arquivos
- `index.html` — o app (o seu original + camada PWA)
- `manifest.json` — identidade do app (nome, ícone, cor)
- `sw.js` — service worker (faz funcionar offline)
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `icon-180.png`, `favicon.png` — ícones

> **Importante:** mantenha todos esses arquivos **juntos, na mesma pasta**. O app procura por eles pelo nome.

---

## Como usar

### Opção A — Publicar no GitHub Pages (recomendada, grátis, com HTTPS)
Assim o "Instalar app" funciona 100% no celular e no PC.

1. Crie um repositório novo no GitHub (ex.: `estuda-bm`).
2. Suba **todos os arquivos desta pasta** para a raiz do repositório.
3. Vá em **Settings ▸ Pages** e, em *Branch*, selecione `main` / pasta `/root`. Salve.
4. Em ~1 minuto o GitHub te dá um endereço tipo
   `https://SEU-USUARIO.github.io/estuda-bm/`.
5. Abra esse endereço no celular ou no PC → aparece o botão **⬇️ Instalar** no topo.

### Opção B — Testar no seu computador antes
Dentro da pasta, rode um servidor local (o PWA precisa de `http://`, não abre bem via `file://`):

```bash
# Python (já vem no Mac/Linux; no Windows instale o Python)
python -m http.server 8080
```
Depois abra `http://localhost:8080` no navegador.

### Opção C — Só abrir o arquivo
Dá pra abrir o `index.html` direto com dois cliques. O app funciona e salva seus dados,
mas o **botão de instalar e o cache offline oficial só ativam quando servido por um endereço**
(Opção A ou B).

---

## Como instalar depois de publicado

- **Android / Chrome / Edge:** toque no botão **⬇️ Instalar** no topo, ou no menu do
  navegador ▸ *Instalar app / Adicionar à tela inicial*.
- **iPhone / Safari:** toque em **Compartilhar** (quadrado com seta) ▸
  **Adicionar à Tela de Início**.
- **Desktop (Chrome/Edge):** ícone de instalar na barra de endereço, ou o botão **⬇️ Instalar**.

---

## Seus dados
Ficam salvos **no navegador de cada aparelho** (`localStorage`). Para levar de um aparelho
a outro, use **Dados ▸ Exportar backup (.json)** num e **Importar backup** no outro.

## Atualizar o app no futuro
Quando quiser publicar uma versão nova, edite o `index.html`, suba de novo e **troque o número
da versão** em `sw.js` (linha `const CACHE = 'estuda-bm-v1';` → `v2`, `v3`...). Isso força os
aparelhos a baixarem a versão atualizada.
