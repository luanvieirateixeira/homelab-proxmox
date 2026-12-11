# 06 · Backup com PBS

**Status:** ✅ · **Data:** 08/12/2026 · **Tempo:** 3hrs

## Objetivo
Backup diário e incremental de todas as VMs e containers do cluster, com restore testado e RTO medido.

## Pronto quando
Job agendado rodando, segundo backup menor que o primeiro, restore testado com o tempo anotado e storage ativo nos 3 nós depois de reiniciar o pve-03.

## Decisões
- PBS em vez de `vzdump` para NFS → deduplicação, backup incremental, verificação de integridade e restore de arquivo individual
- PBS em VM (127, IP .27) no pve-03 → forma suportada oficialmente; os backups de pve-01 e pve-02 ficam em outra máquina física
- Datastore em disco virtual de 150 GB no HDD do pve-03 → não tenho disco externo
- Usuário `backup@pbs` com a role `DatastoreBackup` → o cluster só consegue gravar backups
- VM 127 fora do job → o PBS não faz backup de si mesmo

## Como fiz
1. Criei a VM `pbs` (2 vCPU, 2 GB, disco de 32 GB) e instalei o PBS 4.2
2. Criei o disco de dados no pve-03:

```bash
qm set 127 -scsi1 local-lvm:[x],backup=0
```

3. Troquei o repositório *enterprise* pelo *no-subscription* e atualizei
4. Criei o datastore `backup` (ext4), o usuário `backup@pbs` e a permissão
5. Adicionei o storage `pbs` no cluster, usando o fingerprint do PBS
6. Job diário às 21:00, modo Snapshot, excluindo a VM 127
7. No PBS: prune diário às 22:00 (`keep-daily=[7]`, `keep-weekly=[4]`), GC no sábado às 18:00 e verify diário às 23:00

## Como provei
- [x] 1º backup: 1 GiB lido · 678,9 MiB enviados (comprimidos) · 1 min 18 s
- [x] 2º backup: 10,2 MiB alterados · 624 KiB enviados · 42 s
- [x] Restore do CT para outro ID: 1 min 34 s + 5 s para iniciar → **RTO ≈ 1 min 40 s** (CT de 1 GiB), `md5sum` idêntico
- [x] File Restore de um arquivo
- [x] Verify job sem erros
- [x] Backup feito a partir de outro nó
- [x] Depois do reboot do pve-03, `pvesm status` mostra `pbs` ativo nos 3 nós

## Resultados
- RPO atual: ~24 h (backup diário às 21:00). Aceitável para o lab hoje;
  para o file server e o banco, a meta é 4 h, com jobs adicionais mais adiante.
- RTO medido: ~1 min 40 s para um CT de 1 GiB. Para VMs maiores, a
  estimativa é ~25 min por 20 GiB (HDD a ~13,7 MiB/s).

  ![Backup](../imgs/proxmox-backup.png)

## Problemas
- ID travado em 999 no restore → pela aba do CT o restore sobrescreve o original; para um ID novo, abrir o snapshot pelo storage `pbs`

## Limitações e próximos passos
- O datastore está no mesmo HDD físico do pve-03
- Só há uma cópia, no mesmo local (falta o "1 fora" do 3-2-1)
- Com o pve-03 desligado, os backups dos outros nós falham
- O DR da própria VM `pbs` ainda não foi testado
- Próximo: passo 07 (máquina de controle) e, mais adiante, cópia para o S3 (passo 15)

<details>
<summary>Lembrete: como funcionam job, prune, GC e verify</summary>

```
21:00  JOB      Proxmox cria os backups novos
22:00  PRUNE    PBS apaga versões antigas
18:00  GC       PBS libera o espaço (só aos sábados)
23:00  VERIFY   PBS confere a integridade dos dados
```

| Tarefa | O que faz |
|---|---|
| **Job** | Copia cada VM/CT para o PBS com a máquina ligada (modo Snapshot). A VM 127 fica de fora |
| **Prune** | Aplica a retenção e apaga o "índice" das versões antigas |
| **GC** | Apaga os chunks que nenhuma versão usa mais. É aqui que o espaço volta |
| **Verify** | Lê os dados gravados e detecta corrupção antes de eu precisar restaurar |

**Retenção:** `keep-daily=7` mantém o último backup de cada um dos 7 últimos dias. `keep-weekly=4` mantém o último de cada uma das 4 últimas semanas. As regras se somam (~10 pontos de restauração).

**Por que essa ordem:** o prune vem depois do job (a versão nova já existe), o GC depois do prune (só apaga o que ficou sem uso, e só chunks com mais de ~24 h) e o verify por último (é o mais pesado no HDD).

**Conceitos:** RPO = quanto dado posso perder (~24 h). RTO = quanto tempo levo para voltar.

</details>