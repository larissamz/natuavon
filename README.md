# Guia de Atividades — Natura & Avon

Site estático (HTML, CSS e JS puros — sem build, sem dependências).

## Estrutura

```
index.html          → página inicial (guia: sobre o site)
tutoriais.html      → lista dos tutoriais (com a seção Arquivados)
area.html           → página sobre a área
styles.css          → estilo de todo o site
script.js           → menu mobile + checklist com progresso salvo no navegador
tutorials/          → uma página por atividade
```

## Atenção ao editar

O menu lateral está repetido em todas as páginas. Se adicionar, remover ou renomear
um tutorial, o menu precisa ser atualizado em **todos** os arquivos .html
(e o card correspondente em `tutoriais.html`).

## Publicar alterações (Git Bash, dentro da pasta do projeto)

```
git add .
git commit -m "descreva a mudança"
git push
```

A Vercel publica sozinha depois do push.
