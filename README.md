<div align="center">

# App Mproduções

**Landing page responsiva de uma produtora de eventos, servida por Apache num container Docker.**

![Linguagem](https://img.shields.io/github/languages/top/Sena32/mproducoes-app)
![Status](https://img.shields.io/badge/status-estudo-yellow)

[Imagem no Docker Hub](https://hub.docker.com/repository/docker/ailtonsena/app-mproducoes) · [Reportar problema](https://github.com/Sena32/mproducoes-app/issues)

</div>

## Sobre

Criação do layout e implementação do front-end do site da empresa M Produções, feita em 2020 para estudo de HTML, Sass e JavaScript e de empacotamento com Docker. O site é estático e a imagem roda sobre o Apache (`httpd:2.4`).

## Funcionalidades

- Página inicial e página de contato
- Layout responsivo, com menu para celular e cabeçalho que muda ao rolar a página
- Rolagem suave entre as seções
- Formulário de contato (por enquanto, a mensagem fica só no navegador de quem visita)

## Stack

HTML · Sass/CSS · JavaScript · jQuery · Docker (Apache httpd 2.4)

## Como rodar

Pré-requisito: Docker.

```bash
docker pull ailtonsena/app-mproducoes:1.0.0
docker run -d -p 80:80 --name=ctn1 ailtonsena/app-mproducoes:1.0.0
```

Abra http://localhost. Para gerar a imagem a partir do código:

```bash
git clone https://github.com/Sena32/mproducoes-app.git
cd mproducoes-app
docker build -t ailtonsena/app-mproducoes .
docker run -d -p 80:80 --name mproducoes ailtonsena/app-mproducoes
```

Também é possível abrir o `index.html` direto no navegador.

## Testes

Ainda não há testes automatizados.

## Estrutura

```
index.html     # Página inicial
contato.html   # Página de contato
css/           # Estilos (style.sass compilado em style.css)
js/            # Menu, rolagem suave e formulário (storage.js)
img/           # Imagens
dockerfile     # Imagem baseada em httpd:2.4
```

## O que estudei aqui

- Layout responsivo com HTML e Sass
- Interações com JavaScript e jQuery
- Empacotamento de site estático em imagem Docker e publicação no Docker Hub

## Roadmap

- [x] Página inicial, página de contato e imagem Docker publicada
- [ ] Corrigir o erro de JavaScript em toda carga (chamada `.sidenav()` de um plugin que não é carregado)
- [ ] Corrigir a rolagem suave em links `#` e externos
- [ ] Ligar o formulário a um serviço real, como o Formspree
- [ ] Trocar o texto Lorem ipsum pelo conteúdo real
- [ ] Publicar no GitHub Pages

---
<div align="center">Feito por <a href="https://github.com/Sena32">Ailton Sena</a></div>
