# CHANGELOG

Formato: versão, data, o que mudou. Mudanças nas chaves do `/root/baseline.env` que outros produtos leem (ver
"Contrato do baseline.env" no README) aparecem sempre na subseção **Contrato do baseline.env**: **renomear, remover ou
mudar o formato de uma chave do contrato exige aviso aqui, na mesma versão.**

## 2.3.0 — 2026-12-12

### Corrigido
- **O drop-in do baseline vencia o do produto instalado depois.** O baseline gravava `/etc/systemd/system/apt-daily-upgrade.timer.d/override.conf`; o systemd aplica os drop-ins em ordem de nome e o último vence, então o `override.conf` prevalecia sobre o horário de qualquer produto (ex.: `janela-madrugada.conf`) e o operador tinha de mover o arquivo à mão. Agora o baseline grava **`10-baseline.conf`**, de baixa prioridade (mesmo conteúdo, com uma linha de comentário): um drop-in de nome posterior prevalece, de propósito. `apt-daily.timer` não muda.
  - **Migração:** `override.conf` **exatamente** no formato que as versões ≤ 2.2.2 gravavam (as quatro linhas, com qualquer HH:MM válido) é movido para a pasta de cópias da execução, e o baseline diz. Com qualquer outro conteúdo não é dele: fica onde está e o baseline avisa que ele prevalece. Nada é apagado; nenhum outro arquivo do diretório é tocado.
  - **Horário efetivo:** depois de gravar e recarregar, o baseline lê `systemctl show apt-daily-upgrade.timer -p TimersCalendar` e diz o que vale — `Atualização automática às HH:MM` ou, como AVISO informativo (não é erro), `Atualização automática: vale o horário de <arquivo> (<efetivo>); o do baseline (HH:MM) fica como reserva`. O resumo antes de "Aplicar?" já antecipa o drop-in que prevalece, e o fim repete a frase.
- **Reexecutar o baseline desfazia o ajuste do operador nos pacotes segurados.** A sugestão de `ATUALIZA_SEGURAR` vinha só do `/root/baseline.env`. Agora **o disco vence**: quando o `Package-Blacklist` do `52baseline` difere do valor salvo, a sugestão é o que está hoje no disco, e o baseline diz que diferem. `52baseline` ausente ou ilegível: o valor salvo, como antes.
- **Execução disparada ao reagendar, sem aviso.** Quando o horário que passa a valer mudou e já passou no dia, o baseline avisa **antes** de reiniciar o timer: "o systemd pode disparar a atualização automática agora" (`Persistent=true`).
- A pergunta dos pacotes segurados não tinha como **esvaziar** uma lista sugerida (Enter aceita a sugestão): `nenhum` (ou `-`) agora esvazia.

### Mudou
- **`ATUALIZA_SEGURAR` não recomenda mais `unbound` em servidor DNS.** Segurado, o resolvedor ficava fora das correções automáticas de segurança. Texto novo: pacote segurado não recebe correção de segurança sozinho; em servidor com um produto que cuida do reinício dos próprios serviços (ex.: DNS Admin ≥ 0.34), deixe vazio. Exemplo genérico; padrão de 1.ª execução vazio (já era). Com `unbound` na resposta, AVISO no resumo, no fim e no `baseline-verify` ("o resolvedor não recebe correção de segurança sozinho") — **nunca bloqueia**: a decisão é do operador.
- **Horário sugerido:** de madrugada, fora do pico; servidores redundantes com pelo menos 1 h de diferença. Exemplo "03:30 no primeiro, 04:30 no segundo"; padrão de 1.ª execução **03:30** (era 07:00). A reexecução continua sugerindo o valor salvo.
- `baseline-verify`: "Atualização automática às HH:MM" confere o `10-baseline.conf` (o `override.conf` antigo, no formato do baseline, vira AVISO "rode o baseline para migrar"; nenhum dos dois continua FALHA); item novo **horário efetivo** — OK se é o do baseline, AVISO (nunca FALHA) com o nome do arquivo quando outro prevalece.
- `baseline-verify` não reprova mais o que o operador ou um produto ajustou depois, enquanto o baseline não é reexecutado:
  - pacote que está no `baseline.env` e **não está mais** no `52baseline` (tirado à mão) é **AVISO**, não FALHA: "o disco difere do baseline.env: `<pacote>` foi tirado do 52baseline; a reexecução do baseline alinha". `52baseline` ausente ou ilegível continua FALHA;
  - sem `10-baseline.conf` e sem `override.conf` do baseline (ex.: movido à mão), **mas com outro drop-in prevalecendo**, é **AVISO**: "o arquivo de reserva do baseline não existe; vale o horário de `<arquivo>`; rode o baseline para recriá-lo". Sem nenhum dos dois e sem outro prevalecendo continua FALHA.
- `volta.sh` não muda: a etapa 1 (sistema, atualização automática) nunca entrou na volta automática, que restaura só SSH, UFW e SNMP.
- Testes com `systemctl` falso (drop-ins aplicados em ordem de nome, relógio injetado): gravação, migração, horário efetivo, execução perdida, disco × `baseline.env`, `baseline-verify`. README, `respostas.exemplo.env`, `docs/release-v2.3.0.md`.

### Contrato do baseline.env
- Nenhuma chave alterada, renomeada ou removida. `HORA` e `ATUALIZA_SEGURAR` são estado interno (não fazem parte do contrato): o formato delas não mudou, só a sugestão e o padrão de 1.ª execução de `HORA`.

## 2.2.2 — 2026-11-17

### Novo
- **Agente do virtualizador, detectado sozinho** (sem pergunta ao operador). O `baseline.sh` roda `systemd-detect-virt` (mostrado no resumo) e, na etapa 1, logo depois dos pacotes e antes do SSH/UFW, instala **só se faltar** (`dpkg-query`) e liga o serviço:
  - `kvm`/`qemu` → `qemu-guest-agent` (unidade *static*: só `start`; sobe sozinha no boot pelo udev; a mensagem "disabled or a static unit" não é tratada como erro);
  - `vmware` → `open-vm-tools`; `microsoft` → `linux-cloud-tools-virtual` (`hv-kvp-daemon`, `hv-vss-daemon`) com `systemctl enable --now`;
  - `none` ou outro → nada, só informa.
  - **KVM sem o canal virtio** (`/dev/virtio-ports/org.qemu.guest_agent.0`): o agente não sobe; o baseline instala, **avisa** para marcar "Qemu Agent" na VM do Proxmox (Options › QEMU Guest Agent) e **desligar/ligar** a VM, e segue. Falha de instalação ou de serviço também é só AVISO.
- `baseline-verify`: item novo "agente do virtualizador" — **OK** se o pacote certo está instalado e o serviço ativo (`none` = "máquina física"); **AVISO, nunca FALHA**, caso contrário, com o comando para corrigir.
- Testes com `systemd-detect-virt`, `dpkg-query`, `apt-get` e `systemctl` falsos: kvm, vmware, microsoft, none, outro, kvm sem canal, falha do apt, serviço que não sobe, e o bloco compartilhado idêntico nos dois scripts.
- README: tabela virtualizador → pacote. `docs/release-v2.2.2.md`.

### Contrato do baseline.env
- Nenhuma chave alterada, renomeada ou removida (o virtualizador é detectado a cada execução e não é gravado).

## 2.2.1 — 2026-11-06

### Corrigido
- **`volta.sh` restaura SÓ o que o próprio baseline grava.** Antes ele copiava de volta o diretório `sshd_config.d` e o `/etc/ufw` inteiros: um arquivo/regra de outro produto alterado (ou removido) dentro da janela de 5 min seria revertido (ou ressuscitado). Agora:
  - SSH: apaga o `10-baseline.conf` novo e devolve o de antes (se havia) e o arquivo da v1 que o baseline moveu; nunca toca em outros arquivos de `sshd_config.d`;
  - UFW: apaga as regras marcadas `# baseline:`, recoloca as de antes (lidas do `ufw status` antes de mexer, só no formato exato do baseline), devolve as políticas padrão e ativo/inativo; regras de outros produtos ficam como estão;
  - SNMP: restaura o `snmpd.conf` do backup **só se** o que está lá foi gerado pelo baseline.
- `tests/volta.sh` (36 verificações): um `01-outro.conf` alterado dentro da janela continua como estava depois da volta; arquivo criado/removido por outro produto idem; regras UFW de outros produtos idem.

### Contrato do baseline.env
- Nenhuma chave alterada.

## 2.2.0 — 2026-11-06

Achados da simulação "como cliente" do DNS Admin (VM Ubuntu 24.04 limpa).

### Novo
- **Disco (LVM):** se a raiz está num LV e o VG tem > 1 GB livre, pergunta "Usar todo o disco para o sistema?" (padrão sim) e aplica `lvextend -r -l +100%FREE`. `baseline-verify`: AVISO se sobrar > 1 GB livre no VG da raiz.
- **Relógio:** confere `NTPSynchronized` e o serviço de hora (timesyncd ou chrony); espera até 60 s; AVISO no resumo se persistir; FALHA no `baseline-verify`. Não troca de serviço.
- **Atalhos de terminal:** `ATALHOS` (padrão `r=reset`), um bloco marcado em `/etc/bash.bashrc`, reescrito por inteiro, idempotente; nunca toca `~/.bashrc`. `baseline-verify` confere o bloco e `bash -ic 'alias …'` como root e como o administrador.
- **Ubuntu Pro (opcional):** `PRO_ANEXAR` (padrão nao); token sem eco, por arquivo temporário 0600, nunca em argv/log/`.env`/resumo.
- `docs/release-v2.2.0.md`, README com tabelas das perguntas e a seção "Contrato do baseline.env".

### Corrigido (teste real na VM, 06/11 13:46)
- O autoteste abortava e restaurava SSH/UFW quando outro produto (`01-dns-admin.conf`: `ClientAliveInterval 3`, `ClientAliveCountMax 15`) ordenava **antes** do `10-baseline.conf` e vencia (o sshd usa a 1.ª ocorrência), e o problema só aparecia **depois** de aplicar.
  Agora o baseline detecta isso **antes do resumo** (simulação com `sshd -T -f`): conforto vencido → aviso no resumo e o autoteste espera o valor que vence; segurança com valor menos seguro (Port, PasswordAuthentication, PermitRootLogin, PubkeyAuthentication, AllowUsers…) → **para antes de aplicar**, citando o arquivo; diferença inesperada continua abortando. Nunca edita nem move arquivo de outro produto.
  `baseline-verify`: mesma regra (conforto = AVISO "outro arquivo vence", segurança = FALHA citando o arquivo).

### Corrigido (2.º teste real na VM, 06/11 14:38–14:43)
- **Falso conflito de porta:** `Port 44320` repetida em outro arquivo com o mesmo valor do baseline fazia o resumo parar ("escutaria em: 44320 44320 … Port ACUMULA"). Agora compara o **conjunto** de portas efetivo (sem repetição): só é conflito com porta **a mais** ou se faltar a escolhida (`baseline.sh` e `baseline-verify`).
- **Verify antigo depois de abortar:** toda mensagem "Abortado" diz `Para conferir com a versão nova: sudo bash <pasta do script>/baseline-verify.sh`; o `baseline-verify` imprime a **própria versão** no cabeçalho (além da versão que aplicou o padrão).
- **SNMP com arquivo de outro produto:** o baseline **não sobrescreve** um `snmpd.conf` que não seja seu nem o de fábrica do pacote (aviso no resumo "mantido; só o usuário SNMPv3 é conferido", sem pedir senhas). No `baseline-verify`, escutar em `0.0.0.0:161`/`[::]:161` cobre os endereços esperados, e para `snmpd.conf` de outro produto endereço/localização/contato viram AVISO informativo (`rouser`, "sem community" e o usuário SNMPv3 continuam FALHA).
- **Teste real do SNMP no verify:** cada senha em linha própria com `(digitado: N caracteres)`; testa em `127.0.0.1` **e** no IP ("responde local, não no IP — confira o agentAddress e o UFW"); mostra o **motivo** da falha sem senhas (`Timeout`, `Authentication failure`/`wrong digest`, `Decryption error`, `Unknown user name`); senhas só em `snmp.conf` 0600 apagado no `trap`, nunca no argv.

### Contrato do baseline.env
- Nenhuma chave existente foi renomeada, removida nem mudou de formato.
- Chaves **novas** (não fazem parte do contrato; são estado interno): `DISCO_EXPANDIR`, `ATALHOS`, `PRO_ANEXAR`.
- O contrato passa a ser documentado: `BASELINE_VERSAO`, `ADMIN_USER`, `SSH_PORT`, `GESTAO_SSH`, `SSH_USUARIOS`, `SNMP`, `SNMP_ORIGENS`, `SNMP_USER`, `SNMP_LOCATION`, `SNMP_CONTACT`.

## 2.1.0 — 2026-11-05
- SSH: `AllowUsers` (`SSH_USUARIOS`), `AllowTcpForwarding no`, `AllowAgentForwarding no`, `LoginGraceTime`, `ClientAliveInterval`, `ClientAliveCountMax`.
- Autoteste (login real do administrador pelo loopback) antes do OK; OK com prova no journal e segundo OK; marcador `PENDENTE` quando um reboot desarma a volta automática.
- `baseline-verify`: itens novos pelo `sshd -T -C`; permissões do log/`baseline.env`/cópias.
- Log criado 600; comentário da chave fora do log; temporários apagados no `trap`.
- Testes (`tests/run.sh`, com `sshd` real) e CI; `SHA256SUMS`.

### Contrato do baseline.env
- Nova chave `SSH_USUARIOS`. Nenhuma renomeada ou removida.

## 2.0.0
- Reescrita genérica e interativa (v1 era `g2-baseline`): chaves do `baseline.env` como no contrato do README; lê o `g2-baseline.env` antigo como padrão.
