# 05 · Cluster "homelab"

**Status:** ✅ · **Data:** 06/12/2026 · **Tempo:** 1h

## Objetivo
Juntar pve-01, pve-02 e pve-03 em um cluster Proxmox com quorum.

## Pronto quando
`pvecm status` mostra os 3 nós com `Quorate: Yes`, e o cluster continua funcionando com um nó desligado.

## Decisões
- Cluster de 3 nós → o quorum é 2 de 3 votos, então tolera a queda de um nó sem precisar de QDevice
- O desktop fica fora do cluster → com 4 nós o número de votos seria par, e ele liga e desliga
- Sem storage compartilhado → cada nó usa o disco local; por isso não há HA automático, e a migração de VMs é mais lenta

## Como fiz
1. No pve-01: `pvecm create homelab`
2. No pve-02 e no pve-03: `pvecm add 192.168.1.11`
3. Conferi com `pvecm status`:

```
root@pve-01:~# pvecm status
Cluster information
-------------------
Name:             homelab
Config Version:   3
Transport:        knet
Secure auth:      on

Quorum information
------------------
Date:             Thu Dec 10 23:46:29 2026
Quorum provider:  corosync_votequorum
Nodes:            3
Node ID:          0x00000001
Ring ID:          1.4c
Quorate:          Yes

Votequorum information
----------------------
Expected votes:   3
Highest expected: 3
Total votes:      3
Quorum:           2  
Flags:            Quorate 

Membership information
----------------------
    Nodeid      Votes Name
0x00000001          1 192.168.1.11 (local)
0x00000002          1 192.168.1.12
0x00000003          1 192.168.1.13
```

![Cluster](/home/luan/homelab-proxmox/docs/imgs/proxmox-cluster.png)

## Como provei
- [x] `pvecm status`: 3 nós, `Quorate: Yes`
- [x] Desliguei o pve-03: o cluster continuou `Quorate` com 2 nós
- [x] Religuei o pve-03: voltou a 3 nós
- [x] Hora sincronizada nos 3 nós (`timedatectl`)

## Problemas
Nenhum.

## Limitações e próximos passos
- Desligar 2 dos 3 nós faz o cluster perder o quorum e ficar em somente-leitura
- A rede de gerência e a do corosync são a mesma
- Próximo: passo 06, backup com o PBS
