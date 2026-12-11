# 02 · Hardware e rede

**Status:** 🔨 · **Data:** 10/12/2026 · **Tempo:** 1 h

## Objetivo
Deixar a base física do lab pronta: energia estável e rede local funcionando, com IPs fixos para todas as máquinas.

## Pronto quando
Todas as máquinas ligadas, se comunicando entre si e com a tabela de IPs configurada e documentada.

## Decisões
- Energia por filtro de linha → protege contra oscilação. Nobreak fica para depois (hoje uma queda de energia derruba os 3 nós de uma vez)
- Roteador → switch Gigabit de 5 portas → máquinas → todo o tráfego do lab passa pelo switch
- IPs fixos fora da faixa DHCP do roteador → os hosts não podem mudar de endereço depois de entrarem no cluster

## Como fiz
1. Crimpei 4 cabos de rede e liguei as máquinas ao switch
2. Testei a conectividade com ping entre elas

## Como provei
- [x] Ping entre todas as máquinas
- [ ] Velocidade do link em 1000 Mb/s (`cat /sys/class/net/<interface>/speed`)
- [ ] Faixa do DHCP do roteador sem .11–.13, e IP do desktop reservado pelo MAC
- [ ] Tabela de IPs no README
- [ ] Virtualização (VT-x) ativa e SMART dos HDDs sem alertas

## Problemas
Nenhum.

## Limitações e próximos passos
- Sem nobreak: uma queda de energia desliga tudo
- Próximo: instalação do Proxmox (passo 04)
