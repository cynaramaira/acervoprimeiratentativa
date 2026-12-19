# Acervo Jamildo Melo (Build Jekyll de 15 Anos de Reportagens)- PRIMEIRA VERSÃO QUE NÃO DEU CERTO, SALVO PARA MEMÓRIA

Site estático de arquivo jornalístico em Jekyll (repositório público) desenvolvido por **Cynara Maíra** com auxílio de inteligência artificial para o portal **jamildo.com**.

![Prévia de Acervo Jamildo Melo (Build Jekyll de 15 Anos de Reportagens)](./preview.png)

## Para que serve
Reúne e publica em formato de arquivo estático pesquisável o acervo histórico com mais de 48 mil reportagens e notas de Jamildo Melo sobre política e economia de Pernambuco.

## O que o sistema faz
Organiza o arquivo editorial por data, categorias e paginação (15 itens por página) usando o tema Jekyll adaptado para a marca Acervo Jamildo, com build automatizado no GitHub Actions para lidar com o grande volume de arquivos.

## Acesso online
- **Interface publicada (GitHub Pages):** https://cynaramaira.github.io/acervo/

## Como funciona por baixo dos panos
Gerador estático Jekyll em Ruby 3.2 (`_config.yml`, `Gemfile`, temas SCSS e ~48 mil arquivos de conteúdo), compilado pelo workflow `.github/workflows/jekyll-build.yml` (com timeout estendido para 360 minutos devido ao tamanho do acervo).

- **Visibilidade e linguagem principal:** Repositório público (SCSS).
- **Arquivos principais na raiz:** `.gitattributes`, `.gitignore`, `404.html`, `Gemfile`, `Gemfile.lock`, `LICENSE.txt`, `README.md`, `_config.yml`.
- **Workflows GitHub Actions:** `.github/workflows/jekyll-build.yml`.

## Agendamento e segredos utilizados
Disparo automático em push na branch `main` e manual via `workflow_dispatch`, utilizando apenas o `GITHUB_TOKEN` nativo do GitHub Actions.

## Observações
Substitui o README padrão original do tema (`Affiliates - Free Jekyll Theme`) por documentação fiel ao projeto Acervo Jamildo.

---

> **Nota de transparência e automação:** O código deste repositório foi desenvolvido com auxílio de inteligência artificial como apoio à produção jornalística e à rotina da redação. Este `README.md` foi gerado e padronizado de forma automatizada com o **Antigravity** a partir da leitura dos arquivos reais do repositório (sem expor nenhuma credencial ou segredo).
