# Arquitetura do MVP – Compensa+

## Objetivo
Construir um MVP funcional que conecte WhatsApp → pedido → painel → rota → entrega, com arquitetura simples e escalável.

## Componentes
- **Integração WhatsApp**: WhatsApp Cloud API (ou gateway) para receber/enviar mensagens.
- **Backend (API)**: Node.js + Express para orquestrar fluxos, salvar dados e expor endpoints.
- **Banco de dados**: PostgreSQL para usuários, clientes, pedidos e itens.
- **Painel web**: React ou Next.js, foco em simplicidade e produtividade.
- **Roteirização**: serviço interno que gera lista ordenada e link Google Maps.
- **IA (omini.ia)**: interpretação de mensagens e extração de dados estruturados.

## Fluxo principal
1. **Entrada no WhatsApp**
   - Usuário envia mensagem.
   - Webhook recebe o evento.
2. **Coleta de dados**
   - Bot pergunta nome, endereço, itens, pagamento e observações.
   - Respostas são normalizadas em JSON.
3. **Criação do pedido**
   - Backend cria cliente (se não existir) e pedido com status `aguardando`.
4. **Painel web**
   - Lojista visualiza pedidos e atualiza status.
5. **Roteirização**
   - Lojista gera rota para pedidos do dia.
   - Sistema retorna ordem, link do Google Maps e texto para WhatsApp do entregador.

## Modelo de dados (MVP)
- **usuarios**
  - id, nome, telefone, tipo
- **clientes**
  - id, nome, telefone, endereco
- **pedidos**
  - id, cliente_id, valor, status, observacoes, data
- **itens_pedido**
  - id, pedido_id, nome, quantidade, preco

## Endpoints sugeridos
- `POST /webhooks/whatsapp` – recebe mensagens.
- `POST /pedidos` – cria pedidos (usado pelo bot/IA).
- `GET /pedidos` – lista pedidos com filtros por status.
- `PATCH /pedidos/:id` – atualiza status/dados.
- `POST /rotas/gerar` – gera rota do dia.

## Status de pedido
- aguardando
- confirmado
- em_preparo
- saiu_para_entrega
- entregue
- cancelado

## Evolução futura (pós-MVP)
- Multiusuário por loja.
- Relatórios e analytics.
- Integração com meios de pagamento.
- App do entregador.
