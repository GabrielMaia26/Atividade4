# Atividade4
Plataforma Web para ONGs – Projeto Final Completo

Este repositório contém o projeto completo desenvolvido ao longo das quatro entregas da disciplina de Desenvolvimento Web.
A plataforma foi criada para oferecer a Organizações Não Governamentais (ONGs) uma presença digital moderna, acessível e funcional — permitindo divulgação de projetos, captação de recursos, engajamento de voluntários e comunicação transparente com apoiadores.

 Objetivos do Projeto

Criar estrutura semântica em HTML5

Desenvolver interfaces responsivas usando CSS3 (Flexbox + Grid)

Implementar interatividade com JavaScript Avançado

Transformar o site em uma SPA (Single Page Application)

Aplicar GitFlow com versionamento semântico e PRs

Garantir Acessibilidade WCAG 2.1 – Nível AA

Otimizar o código para produção (minificação e compressão)

Realizar deploy em ambiente de produção (GitHub Pages)

 Funcionalidades da Plataforma
 Página Inicial

Missão, visão e valores

Informações institucionais

Contato e redes sociais

 Projetos

Cards dinâmicos gerados por templates JS

Categorias, indicadores e galeria de imagens

 Engajamento de Voluntários

Listagem de oportunidades

Sistema de candidatura

Histórico do voluntário (localStorage opcional)

 Doações

Página informativa sobre campanhas

Sistema pronto para futura integração com gateway real

 Cadastro

Formulário completo com:

validação (HTML5 + JS)

máscaras

mensagens de erro

agrupamento semântico (fieldset)

⚙ SPA – Single Page Application

Navegação sem recarregar a página

Roteamento via hash (/#home, /#projetos, etc.)

Templates carregados dinamicamente

 Acessibilidade – WCAG 2.1 AA

Navegação por teclado

Alto contraste e modo escuro

Leitura correta por leitores de tela

Estrutura semântica completa

Contraste mínimo de 4.5:1

 Estrutura de Pastas do Projeto
/assets
   /img
/css
   reset.css
   design-system.css
   layout.css
   components.css
/js
   /router
      router.js
   /templates
      homeTemplate.js
      projetosTemplate.js
      cadastroTemplate.js
   /validations
      formValidation.js
   app.js
   main.js
/dist
   style.min.css
   main.min.js
index.html
README.md

🛠 Tecnologias Utilizadas

HTML5

CSS3 (Grid, Flexbox, Design System)

JavaScript Avançado

DOM

SPA

Templates

Eventos

Validação

Git + GitFlow

GitHub Pages

WCAG 2.1 AA

Otimização (minify)

⚙ Versionamento com GitFlow

main → versão estável

develop → desenvolvimento

feature/* → novas funcionalidades

release/* → preparo para entrega

hotfix/* → correções urgentes

✔ Commits semânticos

Exemplos:

feat(router): adiciona sistema de rotas da SPA
fix(form): corrige validação do campo CPF
perf(images): reduz tamanho das imagens para produção
docs(readme): adiciona instruções de execução

✔ Releases (obrigatório)
v1.0.0 – Entrega I
v2.0.0 – Entrega II
v3.0.0 – Entrega III
v4.0.0 – Entrega Final

 Acessibilidade (WCAG 2.1 AA)

textos alternativos em imagens

roles e aria-labels

foco visível

contraste mínimo

navegação por teclado

estrutura semântica organizada

modo escuro

modo alto contraste

🚀 Optimização para Produção

HTML/CSS/JS minificados

imagens comprimidas

remoção de logs

arquivos de produção em /dist

Ferramentas recomendadas (não obrigatórias):

Terser

CleanCSS

Imagemin

 rodar servidor local opcional:

npx serve .

Documentação Completa das Entregas

Entrega I — HTML5

Entrega II — CSS3 + Design System

Entrega III — JavaScript Avançado + SPA

Entrega Final — GitFlow + Acessibilidade + Otimização + Deploy

Todo o conteúdo está consolidado neste README e no repositório final
