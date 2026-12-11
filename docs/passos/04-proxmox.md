# 04 · Proxmox nos três nós

**Status:** 🔨 · **Data:** 10/12/2026 · **Tempo:** 2hrs

## Objetivo
Instalar o Proxmox VE 9.3 nos três notebooks (pve-01, pve-02 e pve-03) e deixar os nós prontos para formar o cluster.

## Pronto quando
Os três painéis web abrem, os nós atualizam sem erro e voltam sozinhos depois de um reboot.

## Decisões
- IP fixo e hostname definidos na instalação (.11, .12 e .13) → hostname e IP não podem mudar depois que o nó entra no cluster
- Repositório *no-subscription* no lugar do *enterprise* → o enterprise exige assinatura paga e dá erro 401 no `apt update`
- Tampa fechada não suspende o notebook → o nó precisa ficar ligado com a tampa fechada

## Como fiz
1. Dei boot pelo pendrive do Ventoy e instalei o Proxmox VE 9.3 em cada notebook, com hostname e IP fixo
2. Ativei o repositório *no-subscription*, desativei o *enterprise* e atualizei os pacotes:

```bash
apt update && apt full-upgrade
```

3. Configurei o `HandleLidSwitch=ignore` em `/etc/systemd/logind.conf` e reiniciei o `systemd-logind`

## Como provei
- [x] Os três nós instalados e acessíveis pela rede (confirmado depois pelo cluster, no passo 05)
- [x] Painel web abre nos três: `https://192.168.1.11:8006`, `.12` e `.13`
- [x] `apt update` sem erro de repositório
- [x] Tampa fechada por 1 minuto sem suspender
- [x] Reboot de cada nó volta sem intervenção

## Problemas
Nenhum

## Próximos passos
Passo 05: criar o cluster.
