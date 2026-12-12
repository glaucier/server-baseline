# v2.3.0 — a atualização automática do baseline cede a vez ao produto instalado depois

> **Rascunho. Publique a release (tag `v2.3.0`) depois do merge e do teste nos servidores.** Contém tudo da v2.2.2; veja o [CHANGELOG](../CHANGELOG.md).

## Corrigido

- **O horário do baseline vencia o do produto.** O baseline gravava `apt-daily-upgrade.timer.d/override.conf`; como o systemd aplica os drop-ins em ordem de nome e o último vence, ele prevalecia sobre o drop-in de qualquer produto instalado depois (ex.: `janela-madrugada.conf`). Agora grava **`10-baseline.conf`**, de baixa prioridade: um drop-in de nome posterior prevalece, sem ninguém mover arquivo. `apt-daily.timer` não muda.
- **O baseline diz o horário que de fato vale** (lido de `systemctl show apt-daily-upgrade.timer -p TimersCalendar`), na etapa 1 e no fim:
  - `[OK] Atualização automática às 03:30`
  - `[AVISO] Atualização automática: vale o horário de janela-madrugada.conf (03:48); o do baseline (03:30) fica como reserva` — informativo, não é erro.
- **Reexecutar não desfaz mais o ajuste feito à mão nos pacotes segurados:** a sugestão passa a ser o que está hoje no `52baseline` (o disco vence o `baseline.env`), e o baseline diz quando os dois diferem.
- **Aviso antes de reagendar:** se o horário que passa a valer mudou e já passou hoje, "o systemd pode disparar a atualização automática agora".

## Mudou

- **`ATUALIZA_SEGURAR` não recomenda mais `unbound`.** Pacote segurado não recebe correção de segurança sozinho; em servidor com um produto que cuida do reinício dos próprios serviços (ex.: DNS Admin ≥ 0.34), deixe vazio. `nenhum` esvazia a lista. Com `unbound` na resposta o baseline e o `baseline-verify` avisam, sem bloquear.
- **Horário sugerido de madrugada:** 03:30 na 1.ª execução (era 07:00); servidores redundantes com pelo menos 1 h de diferença (03:30 e 04:30).
- `baseline-verify`: confere o `10-baseline.conf` e ganhou o item "horário efetivo" (AVISO, nunca FALHA, quando outro drop-in prevalece).

Sem mudança de chaves do `baseline.env` (`HORA` e `ATUALIZA_SEGURAR` são estado interno).

## Atualizando de uma versão anterior

Baixe a v2.3.0 e rode `sudo bash baseline.sh` como sempre. Na etapa 1, a reexecução faz o seguinte:

| O que há no servidor | O que a reexecução faz |
|---|---|
| `override.conf` deixado pelo baseline ≤ 2.2.2 (as quatro linhas que ele gravava, com qualquer HH:MM) | grava o `10-baseline.conf` e **move** o `override.conf` para `/root/baseline-backup-<data>/apt-daily-upgrade.timer.d/`, dizendo que moveu. O resumo, antes de "Aplicar?", já anuncia |
| `override.conf` que **você já moveu ou apagou à mão** | **nada a migrar**: só grava o `10-baseline.conf` |
| `override.conf` com qualquer outro conteúdo (editado, ou de outro produto) | não é do baseline: **fica onde está**, e o baseline avisa que ele prevalece |
| drop-in de um produto com nome posterior (ex.: `janela-madrugada.conf`) | não é tocado e **continua valendo**; o baseline informa o horário dele e deixa o seu como reserva |
| `unbound` no `baseline.env`, mas **já tirado à mão** do `52baseline` | a sugestão da pergunta é a do disco (vazia) e o baseline diz que diferem: Enter mantém o resolvedor recebendo correção de segurança |
| `unbound` ainda no `52baseline` | a sugestão continua `unbound` (a decisão é sua), com AVISO no resumo; para tirar, responda `nenhum` (ou a lista sem ele) |
| `HORA` salvo (ex.: 06:00 ou 07:00) | continua sendo a sugestão; o padrão 03:30 só vale na 1.ª execução. Se a mudança de horário fizer o horário efetivo já ter passado no dia, o baseline avisa antes de reagendar |

Até a reexecução, o `baseline-verify` da v2.3.0 **não reprova** o que foi ajustado à mão; só avisa, e rodar o baseline limpa os avisos:

| O que há no servidor | `baseline-verify` antes da reexecução |
|---|---|
| ainda o `override.conf` do baseline | AVISO "rode o baseline para migrar" |
| `override.conf` já movido à mão e o drop-in de um produto prevalecendo | AVISO "o arquivo de reserva do baseline não existe; vale o horário de `<arquivo>`; rode o baseline para recriá-lo" |
| `override.conf` já movido à mão e **nenhum** outro drop-in com horário | FALHA em "Atualização automática às HH:MM" (não há horário do baseline nem de ninguém) |
| pacote no `baseline.env` que foi tirado do `52baseline` | AVISO "o disco difere do baseline.env: `<pacote>` foi tirado do 52baseline; a reexecução do baseline alinha" |
| `52baseline` ausente ou ilegível | FALHA, como antes |

## Checklist do teste nos servidores

1. Servidor com o produto já instalado e o `override.conf` já movido à mão: rodar o baseline → `[AVISO] … vale o horário de <drop-in do produto> (<hora>); o do baseline (<hora>) fica como reserva`; `systemctl show apt-daily-upgrade.timer -p TimersCalendar` continua mostrando a hora do produto; a pergunta dos pacotes segurados sugere vazio e diz que difere do `baseline.env`.
2. Servidor só com o baseline ≤ 2.2.2: rodar → `override.conf` na pasta de cópias, `10-baseline.conf` no lugar, `[OK] Atualização automática às HH:MM`.
3. `sudo baseline-verify` nos dois: sem FALHA na seção "Sistema"; no primeiro, AVISO no item "horário efetivo" com o nome do drop-in do produto.

## Verificação (SHA-256)

```
6ad453d6eb52e1b33cdcb3999c7fe1076b1588e002b843244237c09ba52900d8  baseline.sh
cff9badcde992a1d67ba399d610eb4b1d916b91fb430fe49552d0f71accdf221  baseline-verify.sh
```

```bash
cd /tmp
curl -fsSLO https://raw.githubusercontent.com/glaucier/server-baseline/v2.3.0/baseline.sh
curl -fsSLO https://raw.githubusercontent.com/glaucier/server-baseline/v2.3.0/baseline-verify.sh
curl -fsSLO https://raw.githubusercontent.com/glaucier/server-baseline/v2.3.0/SHA256SUMS
sha256sum -c SHA256SUMS
```

Mudanças em relação à v2.2.2: https://github.com/glaucier/server-baseline/compare/v2.2.2...v2.3.0
