# ADR-001: Padrão Outbox no MySQL para eventos de webhook

- **Status:** Aceito
- **Data:** reunião técnica de quinta-feira, 09:00 (decidido às [09:08])
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)
- **Consultados:** Marcos (PM), Sofia (Segurança)

## Contexto

Três clientes B2B querem saber em menos de 10 segundos quando o status de um pedido muda ([09:00] Marcos, [09:02] Marcos). A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de um `prisma.$transaction` que já faz três coisas:

1. atualiza `orders`;
2. insere em `order_status_history`;
3. debita ou repõe `stock_quantity` dos produtos, conforme `shouldDebitStock` e `shouldReplenishStock` em `src/modules/orders/order.status.ts`.

A transação "já é pesada" ([09:04] Bruno). A aplicação não tem fila, broker nem mecanismo de eventos. A única infraestrutura disponível é o MySQL acessado via Prisma (`prisma/schema.prisma`). O time é pequeno ([09:07] Diego).

O problema é registrar o evento de forma **consistente** com a mudança de status: nenhum status pode mudar sem o evento sair, e nenhum evento pode sair de uma mudança que deu rollback ([09:06] Diego, [09:40] Bruno).

## Decisão

Adotar o **padrão Transactional Outbox** usando o MySQL que já existe:

- Na mesma transação de `changeStatus`, depois de inserir em `order_status_history`, inserir também o evento numa tabela `webhook_outbox` ([09:06] Diego, [09:40] Bruno).
- Se a inserção na outbox falhar, a transação inteira dá rollback e o status não muda ([09:40] Bruno, [09:41] Diego).
- A outbox tem índice em `status` (pendente, processando, falhou, entregue) e em `created_at`. O worker lê pendentes em lotes pequenos ([09:08] Diego). O consumo está descrito no [ADR-002](ADR-002-worker-separado-em-polling.md).
- As chaves primárias são UUID, seguindo o padrão do projeto ([09:51] Larissa; todos os models de `prisma/schema.prisma` usam `@default(uuid()) @db.Char(36)`).

## Alternativas consideradas

### A1. Envio HTTP síncrono dentro de `changeStatus`, descartada

- **Prós:** mais simples; nenhuma tabela nem processo novo.
- **Contras:**
  - Um cliente lento seguraria a transação e travaria a mudança de status de outros pedidos ([09:04] Bruno).
  - Com o cliente fora do ar, não há saída boa: dar rollback na mudança de status não faz sentido ([09:04] Bruno).
  - Diego considerou "fora de questão" ([09:06]).

### A2. Fila externa (Redis Streams / Redis Cluster), descartada

- **Prós:** feita para mensageria, com consumidores reativos.
- **Contras:**
  - Exige subir e operar infraestrutura nova ([09:07] Larissa).
  - Para um time pequeno, é overengineering ([09:07] Diego).
  - Gravar no banco e publicar na fila são duas operações que não participam da mesma transação, então volta o problema de consistência que a outbox resolve.

## Consequências

### Positivas

- **Atomicidade:** evento e mudança de status são confirmados ou desfeitos juntos ([09:06] Diego).
- Nenhuma infraestrutura nova: mesmo banco, mesmo Prisma, mesmo backup.
- A disponibilidade do cliente deixa de afetar `changeStatus`.
- A outbox também serve como trilha de auditoria do que foi gerado.

### Negativas

- `changeStatus` ganha mais um `INSERT`, o que aumenta um pouco a duração da transação.
- A entrega passa a ser assíncrona, com latência mínima igual ao intervalo de polling ([09:10] Larissa).
- A tabela cresce continuamente. O arquivamento de linhas entregues (cerca de 30 dias) ficou **fora do escopo** desta feature ([09:08] Diego).
- O MySQL também passa a funcionar como fila: polling gera carga constante de leitura.

### Trade-off

Troca-se latência e uma pequena sobrecarga na transação por consistência forte e zero infraestrutura nova. Para um time pequeno com meta de menos de 10s, esse é o equilíbrio certo.

## Referências

- Transcrição: [09:03]–[09:08], [09:40]–[09:41], [09:48], [09:51]
- Código: `src/modules/orders/order.service.ts` (`changeStatus`), `prisma/schema.prisma`
- Relacionados: [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-007](ADR-007-payload-snapshot-e-filtro-na-insercao.md)
