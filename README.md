# Clínica Movimento Livre – Avaliação fisioterapêutica gratuita

Projeto de recuperação do curso NoCode e LowCode (SENAI/SC). Página de campanha e automação no n8n que recebe os pedidos de avaliação, valida os dados e prioriza o retorno da recepção.

## Links da entrega

- **Vídeo (até 5 min):** https://drive.google.com/file/d/1AbM0Xhtu21YVsfDsTW-j8c5l6mlG6n8V/view?usp=drive_link
- **Repositório (página e workflow):** https://github.com/AndradeJuliana96/movimento-livre

## O problema

A clínica atende os pedidos de avaliação por ordem de chegada. Quem tem pós-cirúrgico ou dor forte espera na mesma fila de quem só quer uma avaliação de rotina, e alguns desistem e procuram outra clínica. Além disso, dor e queixa são dados de saúde, então o pedido só pode ser aceito com o consentimento da pessoa (LGPD).

## Como a solução funciona

1. A pessoa preenche o formulário da página (`index.html`), marca o consentimento e envia.
2. O webhook do n8n recebe o pedido.
3. O fluxo padroniza os dados: nome sem espaços sobrando e com a primeira letra maiúscula, e-mail em minúsculas, WhatsApp só com números e dor convertida em número.
4. O fluxo valida o pedido. Se houver erro, a página mostra uma mensagem clara e o pedido para ali.
5. A regra de prioridade classifica o pedido como urgente, prioritário ou rotina.
6. A integração externa avisa a recepção.
7. O pedido é registrado na tabela `Pedidos`.
8. A página mostra a resposta conforme a prioridade.

## A regra de prioridade

| Prioridade | Quando | Resposta na página | Lista |
|---|---|---|---|
| Urgente | queixa pós-cirúrgico **ou** dor de 7 a 10 | "A clínica liga para você hoje." | hoje |
| Prioritário | dor de 4 a 6 | "Retornamos em até 1 dia útil." | dia seguinte |
| Rotina | dor de 0 a 3 | "Retornamos em até 3 dias úteis." | semana |

Pós-cirúrgico vale mais que a dor: pós-cirúrgico com dor 3 é urgente.

## Validações

Nome obrigatório, e-mail válido, WhatsApp com DDD, dor de 0 a 10 (número), consentimento marcado, campo isca contra robô e pedido repetido (mesmo WhatsApp no mesmo dia). Cada erro volta para a página com uma mensagem clara.

## Integração externa

**Telegram:** quando o pedido é urgente, a recepção recebe na hora um aviso com nome, WhatsApp, unidade, queixa, dor e período. A chave do bot fica guardada na credencial do n8n, não no fluxo.

## Como testar

1. Rode o n8n no computador: `npx n8n` (abre em http://localhost:5678).
2. Importe o `workflow.json` (menu de três pontos > Import from file).
3. Crie a tabela `Pedidos` (Data tables) com as colunas de texto: `nome`, `whatsapp`, `email`, `unidade`, `queixa`, `dor`, `periodo`, `consentimento`, `prioridade`, `lista`, `data`, `mensagem`. Nos nós `Buscar pedido de hoje` e `Registrar pedido`, selecione essa tabela.
4. No nó do Telegram, escolha a sua credencial e troque `SEU_CHAT_ID` pelo seu chat id.
5. Publique o workflow (a página usa a URL de produção `http://localhost:5678/webhook/movimento-livre`).
6. Abra o `index.html` no navegador e envie os casos abaixo.

| Caso | Resultado esperado |
|---|---|
| Carlos, pós-cirúrgico, dor 3 | urgente |
| Fernanda, coluna, dor 8 | urgente |
| Roberto, ombro, dor 5 | prioritário |
| Patrícia, outro, dor 1 | rotina |
| Dor "doze" ou 15 | erro: a dor precisa ser um número de 0 a 10 |
| Sem consentimento | erro: não envia sem autorização |
| Mesmo WhatsApp duas vezes no mesmo dia | erro: pedido repetido |

## Arquivos

- `index.html`: página da campanha com o formulário.
- `workflow.json`: workflow do n8n exportado.
