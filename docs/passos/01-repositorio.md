# 01 · Repositório

**Status:** ✅ · **Data:** 10/12/2026 · **Tempo:** 1 h

## Objetivo
Criar a base do projeto: um repositório no GitHub para documentar cada passo e servir como registro de evolução e apresentação do homelab.

## Pronto quando
O repositório está estruturado para funcionar como "docs as code", com a documentação versionada junto com o código.

## Decisões
- Um único repositório para código, docs e diagramas → tudo descreve o mesmo estado do lab
- Repositório público → serve de portfólio, então nada de segredos no Git (`.gitignore` antes do primeiro commit)

## Como fiz
Criei o repositório `homelab`, montei a estrutura de pastas (`docs/`, `terraform/`, `ansible/`, `docker/`), o `.gitignore` e o README inicial.

## Como provei
- [ ] Clonei em uma pasta limpa e o README renderiza bem
- [ ] Os links do roadmap apontam para arquivos que existem
- [ ] Um `.env` de teste não aparece no `git status`

## Problemas
Nenhum.

## Próximos passos
Passo 02: hardware e rede.
