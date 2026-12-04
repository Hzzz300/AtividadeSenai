<div align="center">

# 🎮 LH Games · loja virtual de jogos

**Site de uma loja de games feito no curso de Programação de Computadores do SENAI (2023): vitrine com carrossel, cards de produtos, login e cadastro.**

![HTML5](https://img.shields.io/badge/HTML5-6d28d9?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-a855f7?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ec4899?logo=javascript&logoColor=white)
![Bootstrap 5](https://img.shields.io/badge/Bootstrap-5.2-8b5cf6?logo=bootstrap&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery-3.6-6d28d9?logo=jquery&logoColor=white)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo%20(acad%C3%AAmico)-4ade80)

**[▶ Ver demo ao vivo](https://hzzz300.github.io/AtividadeSenai/)**

</div>

---

## 🖼️ Telas

<p align="center"><img src="docs/home.png" alt="Página inicial da LH Games com carrossel e os mais vendidos" width="85%"/></p>
<p align="center"><img src="docs/login.png" alt="Tela de login da LH Games" width="85%"/></p>

## 💡 O que é e por que foi feito

Atividade final do módulo de front-end do curso **Programação de Computadores (SENAI São Paulo, 2022–2023)**. O desafio era construir, do zero, a vitrine de uma loja virtual com:

- página inicial com **navbar responsiva**, **busca**, **carrossel de banners** e **cards de produtos**;
- página de **login** com validação e um **formulário de cadastro** que aparece e some com animação;
- tudo versionado com **Git** e publicado no GitHub.

Foi o meu primeiro site completo, com identidade visual própria (logo e banners em neon).

## ✨ Funcionalidades

| Recurso | Como foi feito |
|---|---|
| Navbar responsiva com menu "hambúrguer" | Componente `navbar` do Bootstrap 5 |
| Carrossel de banners | Componente `carousel` do Bootstrap |
| Vitrine "Os mais vendidos" | `card-group` com imagem, descrição e preço |
| Botão "Voltar ao topo" | `window.scrollTo` com rolagem suave (`js/script.js`) |
| Login | Função `login()` que valida usuário e senha e redireciona |
| Cadastro com animação | jQuery `slideToggle` / `hide` (`js/jquery-script.js`) |

## 🧱 Estrutura

```
AtividadeSenai/
├── index.html          # vitrine: navbar, carrossel e produtos
├── login.html          # login + cadastro
├── css/estilo.css      # estilos próprios por seção
├── js/script.js        # voltar ao topo, login e cadastro
├── js/jquery-script.js # animação do formulário de cadastro
├── img/                # logo, banners e capas
└── docs/               # prints usados neste README
```

## 🚀 Como rodar

**Online:** https://hzzz300.github.io/AtividadeSenai/ (GitHub Pages).

Localmente não precisa instalar nada: é HTML estático.

```bash
git clone https://github.com/Hzzz300/AtividadeSenai.git
cd AtividadeSenai
# abra o index.html no navegador, ou sirva a pasta:
python -m http.server 8000   # e acesse http://localhost:8000
```

> O Bootstrap e o jQuery vêm de CDN, então a página precisa de internet para ficar com o visual certo.

**Login de demonstração:** usuário `admin`, senha `q1w2e3r4`.

## 📚 O que aprendi

- **HTML semântico** (`header`, `main`, `section`, `footer`) e organização em pastas.
- **Bootstrap 5** para layout responsivo sem escrever media queries na mão.
- **JavaScript no DOM**: ler campos, validar e redirecionar; e **jQuery** para animações.
- **Git e GitHub** no fluxo real: `init`, `add`, `commit`, `push`, branch e merge.

### Olhando hoje, o que eu faria diferente

- ⚠️ **O login é só no navegador.** Usuário e senha ficam no próprio JavaScript, então qualquer pessoa vê no código-fonte. Serve para treinar validação de formulário, mas autenticação de verdade precisa de um back-end, senha com hash e sessão.
- Os produtos estão escritos à mão no HTML; numa versão real viriam de uma API ou de um arquivo JSON.
- Faltam acessibilidade (textos alternativos melhores, contraste) e testes.

## 🛠️ Manutenção em 2026

Revisão rápida feita ao organizar o portfólio, sem mudar o projeto original:

- corrigido o erro de digitação `bahavior` → `behavior`, que impedia a rolagem suave do "Voltar ao topo";
- textos corrigidos ("Desenvolvido", "Promoções") e `alt` no logo;
- adicionados os prints e este README;
- publicado no GitHub Pages como demo ao vivo.

## 🔗 Repositórios relacionados

Mesma atividade em outras entregas do curso:
[front-endsenai](https://github.com/Hzzz300/front-endsenai) (primeira versão) ·
[rec-front-end-senai](https://github.com/Hzzz300/rec-front-end-senai) (entrega de recuperação, com o registro dos comandos Git) ·
[rec-back-end-senai](https://github.com/Hzzz300/rec-back-end-senai) (back-end em C#).

## 📌 Status

✅ **Concluído (projeto acadêmico, 2023).** Mantido como registro da minha evolução; não recebe novas funcionalidades.

---
<div align="center">Feito por <a href="https://github.com/Hzzz300">Patryck Hartz</a> 💜 · SENAI São Paulo, 2023</div>
