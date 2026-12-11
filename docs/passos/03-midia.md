# 03 · Mídia de instalação

**Status:** ✅ · **Data:** 06/12/2026 · **Tempo:** 30 min

## Objetivo
Criar um pendrive de instalação com Ventoy para instalar o Proxmox VE nos três notebooks.

## Pronto quando
O pendrive dá boot e abre o instalador do Proxmox nos notebooks.

## Decisões
- Ventoy em vez de gravar a ISO direto no pendrive → basta copiar arquivos para dentro dele, e o mesmo pendrive serve para as próximas ISOs (PBS, Windows Server, VirtIO)

## Como fiz
1. Instalei o Ventoy em um pendrive com espaço livre
2. Copiei a ISO do Proxmox VE 9.3 para dentro dele
3. Dei boot nos notebooks pelo pendrive

![Homelab](/home/luan/homelab-proxmox/docs/imgs/proxmox-install.jpeg)

## Como provei
- [x] O instalador do Proxmox abriu nos três notebooks

## Problemas
Nenhum.

## Próximos passos
Passo 04: instalar o Proxmox nos três nós.
