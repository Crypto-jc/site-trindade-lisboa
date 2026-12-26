# Site Institucional – Trindade & Lisboa Advocacia e Consultoria (PWA)

**Projeto:** Site institucional com foco em atendimento ao cliente, instalável como aplicativo (PWA) em Android e iOS.

**Responsável:** Dr. Júlio César Trindade – OAB/MG 162538  
**WhatsApp oficial:** (55) 31 98827-2130  
**Repositório:** [Crypto-jc/site-trindade-lisboa](https://github.com/Crypto-jc/site-trindade-lisboa)  
**URL publicada:** https://crypto-jc.github.io/site-trindade-lisboa/  
**Status:** Homologado em 26/12/2026  
**Hospedagem:** GitHub Pages (gratuita)  
**Tecnologia:** HTML5, CSS3, JavaScript puro, PWA (manifest + service worker)

---

## Estrutura de arquivos

| Arquivo | Função |
|---|---|
| `index.html` | Página principal com todas as seções/páginas (Início, O escritório, Equipe, Atuação, Atendimento, Conteúdos, Contato) |
| `manifest.json` | Configuração do PWA (nome, ícones, cores, modo standalone) |
| `sw.js` | Service Worker (cache network-first, versão `tl-advocacia-v7`) |
| `cabecalho.jpg` | Banner do topo (imagem panorâmica do escritório) |
| `balanca-fundo.jpg` | Imagem de fundo do Hero (balança de bronze limpa, sem texto) |
| `foto-julio.jpg` | Foto do Dr. Júlio César Trindade (card da Equipe) |
| `icone.svg` | Ícone vetorial do PWA |
| `icone-192.png` | Ícone PWA 192x192 (Android/iOS) |
| `icone-512.png` | Ícone PWA 512x512 (Android/iOS) |
| `README.md` | Este documento |

---

## Tema visual

- **Fundo escuro:** `#111310`
- **Fundo claro (conteúdo):** `#f6f3eb`
- **Cartões:** `#fdfbf7`
- **Dourado principal:** `#c5a059`
- **Dourado claro (destaque):** `#d4b46a`
- **Texto escuro:** `#1c1e1b`
- **Texto suave:** `#5a5d56`
- **Fontes:** `Cormorant Garamond` (títulos) + `Inter` (corpo)

---

## Estrutura de navegação

O menu superior alterna entre páginas via JavaScript (`showPage('id')`), sem recarregar:

- `#inicio` – Hero "Direito com clareza."
- `#escritorio` – O escritório
- `#equipe` – Equipe do escritório
- `#atuacao` – Áreas de atuação
- `#atendimento` – Etapas de atendimento
- `#conteudos` – Guias expansíveis
- `#contato` – Contato e localização + FAQ

---

## Cabeçalho (banner)

- Banner `cabecalho.jpg` exibido em largura total, altura proporcional (sem cortes).
- Menu posicionado no **topo direito** (sobreposto), compacto, com fundo escuro translúcido, sem cobrir a palavra "LISBOA".
- Altura do cabeçalho calculada dinamicamente via JS (`--header-h`).

---

## PWA (Aplicativo Web Progressivo)

- Instalável em **Android (Chrome)** e **iOS (Safari)**.
- **Android:** botão/menu do Chrome "Instalar aplicativo".
- **iPhone:** Safari → Compartilhar → "Adicionar à Tela de Início".
- Selos Google Play e App Store presentes no rodapé (apontam instruções de instalação; podem ser trocados pelos links das lojas quando publicados).
- Service Worker atual: `tl-advocacia-v7` (network-first, limpa caches antigos).

---

## Como solicitar alterações no futuro

Ao pedir ajustes, referencie o projeto pelo nome:

> **"No projeto Site Trindade & Lisboa (PWA)..."**

Exemplos de pedidos:
- Alterar número de WhatsApp;
- Adicionar/remover área de atuação;
- Trocar a imagem de fundo do Hero;
- Ajustar texto, cores ou altura do banner;
- Publicar links reais da Play Store / App Store.

---

## Publicação

- O site é publicado automaticamente pelo **GitHub Pages** a partir da branch `main`.
- Após qualquer alteração no `index.html`, aguardar 1–2 minutos e abrir com **Ctrl + F5**.

---

© 2026 Trindade & Lisboa Advocacia e Consultoria – Todos os direitos reservados.
