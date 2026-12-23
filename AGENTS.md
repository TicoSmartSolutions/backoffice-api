# backoffice-api

> **Proposta (melhoria futura):** este serviço está fora do escopo da primeira entrega (ver [Melhorias futuras](https://github.com/TicoSmartSolutions/mcp/blob/main/README.md#melhorias-futuras)). O texto abaixo é só a proposta, para quando ele entrar. Ele considera outras melhorias futuras, como login do time (SSO), banco de documentos (Firestore), Cloud Storage (GCS), BigQuery, Pub/Sub e as ações de captura, cancelamento e estorno no `payment-strategies`.

## Resumo

Painel interno do time de operação e suporte. Mostra a jornada de cada protocolo, a fila manual e as mensagens com erro, e permite agir (estornar, liquidar manualmente, reprocessar, mudar configurações). O backoffice lê os dados e grava as configurações que não têm API dona. Mudanças em pedidos e fetchers passam pela API dona.

Arquitetura **planejada**: o repositório ainda está vazio. A visão global está no [AGENTS.md do mcp](https://github.com/TicoSmartSolutions/mcp/blob/main/AGENTS.md).

## Responsabilidades

Faz:

- **Linha do tempo do protocolo:** consulta, fetchers tentados, cobrança e liquidação, a partir dos eventos.
- **Fila manual:** itens que não puderam ser liquidados e pedidos com chargeback (contestação da compra pelo dono do cartão), com o motivo.
- **Revisão manual do antifraude:** pedidos em revisão, com a decisão de aprovar ou recusar enviada à `payments-api`.
- **DLQ** (fila de mensagens com erro) de cada assinatura, com opção de reprocessar.
- **Conciliação:** relatórios dos gateways contra os pedidos e extratos dos bancos contra as liquidações.
- **Ações:** estorno, liquidação manual e reprocessamento de item.
- **Configurações:** fetchers (prioridade, peso, rate limit, timeout, retry) pelo `fetcher-orchestrator-api`. As que não têm API dona (validade da consulta, prazo do cache, parâmetros de juros, parâmetros da simulação como desconto do PIX, taxa e máximo de parcelas do cartão, rotas de gateway, listas internas de bloqueio do antifraude, bancos liquidantes e feature flags) são gravadas direto no Firestore, com registro de quem mudou, quando e o valor anterior.
- Acesso por **SSO**, com perfis e registro de quem fez o quê.

Não faz:

- Gravação no PostgreSQL. Para mudar pedidos e itens, chama a `payments-api`, que registra quem fez.
- Gravação na configuração dos fetchers. Chama o `fetcher-orchestrator-api`.

## Comunicação

| Tipo | Com quem | O quê |
|---|---|---|
| HTTP (recebe) | `api-gateway` | Telas do painel (só SSO) |
| HTTP (chama) | `payments-api` | Decisão da revisão manual do antifraude, estorno, liquidação manual e reprocessamento de item |
| HTTP (chama) | `fetcher-orchestrator-api` | Configuração dos fetchers |
| Pub/Sub | DLQs | Lê as mensagens com erro e as devolve ao tópico original |

## Dados

| Banco | Uso |
|---|---|
| PostgreSQL | Só leitura, pela réplica de leitura. |
| Firestore (MongoDB no local) | Lê os caminhos das respostas brutas, logs de negócio e configurações. Grava só as configurações sem API dona e o registro de mudanças. |
| GCS (pasta local no ambiente local) | Só leitura: abre o arquivo da resposta bruta pelo caminho guardado no Firestore. |
| BigQuery | Só leitura: histórico, linha do tempo e conciliação. No ambiente local, lê do emulador do BigQuery. |

## Padrões

| Problema | Padrão |
|---|---|
| Uma tela ou ação por caso de uso | **Facade** |
| Ações que precisam de perfil, motivo e registro | **Command** com **Decorator** de permissão e auditoria |
| Conciliação com fontes diferentes (gateways e bancos) | **Adapter** por relatório |

## A validar

- **Telas do painel:** nenhum repositório faz hoje o frontend do backoffice. Falta definir se ele fica num repositório próprio, dentro do `frontend-web` ou servido pela própria `backoffice-api`.

## Relacionados

- [AGENTS.md do mcp](https://github.com/TicoSmartSolutions/mcp/blob/main/AGENTS.md): visão global, eventos e padrões comuns.
- [payments-api](https://github.com/TicoSmartSolutions/payments-api/blob/main/AGENTS.md): ações de pedido e liquidação.
- [fetcher-orchestrator-api](https://github.com/TicoSmartSolutions/fetcher-orchestrator-api/blob/main/AGENTS.md): configuração dos fetchers.
