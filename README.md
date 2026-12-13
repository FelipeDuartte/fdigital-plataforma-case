# FDigital Plataforma: e-commerce + PDV multi-loja

> Plataforma que eu projetei e desenvolvi sozinho, em produção numa distribuidora de bebidas.
> O código-fonte é privado. Este repositório mostra a arquitetura, as telas e alguns trechos do código.

## O problema

Pequenos comércios usam uma ferramenta para vender pela internet, outra no balcão e uma planilha para o fiado e as contas. O estoque nunca bate e ninguém sabe quanto sobrou no fim do mês.

## O que a plataforma faz

| Parte | O que entrega |
|---|---|
| **Site da loja** | Catálogo, carrinho, frete por bairro, retirada, Pix e cartão online, acompanhamento do pedido em tempo real |
| **Painel admin** | Pedidos ao vivo, atribuição de entregador, mapa de entregas, relatórios |
| **PDV desktop** (Windows/macOS) | Venda no balcão, pagamento dividido, fiado, caixa com fechamento por forma de pagamento, estoque, contas a pagar, relatórios de margem |
| **App do entregador** | Lista das entregas, navegação e localização em tempo real |

Tudo isso roda sobre **um único banco multi-loja**: cada loja tem seus dados isolados, e o mesmo PDV serve qualquer loja a partir do login.

## Arquitetura

```mermaid
flowchart LR
  subgraph Clientes
    S[Site da loja<br/>React + Vite]
    A[Painel admin]
    E[App do entregador]
    P[PDV desktop<br/>Tauri + React]
  end

  subgraph Supabase
    DB[(Postgres<br/>RLS por loja)]
    RT[Realtime]
    EF[Edge Functions<br/>Deno]
    ST[Storage<br/>atualizações do PDV]
  end

  S & A & E -->|Vercel| DB
  P --> DB
  S & A & E & P <--> RT
  S -->|criar pedido| EF
  P -->|venda| EF
  EF --> PAY[Gateway de pagamento]
  EF --> WA[WhatsApp Cloud API]
  P -.->|auto-update assinado| ST
```

**Decisões principais:**
- **O preço nunca vem do navegador.** Total, frete, desconto e taxa do cartão são recalculados no servidor (edge function) a partir do banco.
- **Isolamento entre lojas no banco, não no front.** Toda tabela tem Row Level Security por `store_id`. Um admin não lê nem altera outra loja, mesmo forjando requisições.
- **Dados sensíveis separados.** Custo e fornecedor ficam numa tabela só de admin, e o catálogo público só expõe as colunas do site.
- **Webhooks verificados.** O pagamento é confirmado direto com o gateway, e o webhook do WhatsApp é validado por HMAC.
- **PDV com atualização automática assinada** e as mesmas regras de cálculo do site.

## Stack

React 19 · Vite · Tauri 2 (Rust) · Supabase (Postgres, RLS, RPCs, Realtime, Edge Functions em Deno) · Vercel · GitHub Actions · Vitest + Testing Library · pgTAP

## Qualidade

| | |
|---|---|
| Testes de front, hooks e edge functions (Vitest) | **510** |
| Testes do banco: RLS, permissões, regras de negócio (pgTAP) | **197** |
| Migrations versionadas | **65** |
| CI | lint + testes a cada push; build do PDV com release assinada |

Cada mudança no banco passa primeiro por um **ambiente de teste separado**, com lojas fictícias, e só depois vai para a produção.

## Telas

<!-- Use só a loja de teste nas imagens, nunca dados reais -->
| Site | Admin |
|---|---|
| ![Site](docs/site.png) | ![Admin](docs/admin.png) |

## Trechos do código

**Taxa do cartão**: a maquininha desconta a taxa do valor cobrado. Por isso é `total ÷ (1 − taxa)`, e não `total × (1 + taxa)`, para a loja receber exatamente o valor da venda. A mesma conta existe no PDV, no site, na edge function e no banco, e há testes em todos.

```js
export function applyCreditCardFee(total, installments, rateTable) {
  const rate = Number(rateTable[installments] ?? 0);
  if (!(rate > 0 && rate < 1)) return roundCents(total);
  return roundCents(total / (1 - rate));
}
```

**Teste de isolamento entre lojas** (pgTAP): o admin da loja A tenta ler e alterar a loja B.

```sql
select tests.como(tests.id('admin_a'), tests.id('loja_a'));

select is((select count(*)::int from products where store_id = tests.id('loja_b')), 0,
  'admin A: não vê produtos da loja B');

select throws_ok(
  $$ insert into products (store_id, id, name, category, price, stock)
     values (tests.id('loja_b'), 'intruso', 'Intruso', 'x', 1, 1) $$,
  '42501', null, 'admin A: não consegue cadastrar produto na loja B');
```

**Catálogo público**: só produtos ativos e visíveis no site, da loja atual.

```sql
create policy "products_public_read" on public.products
  for select to anon, authenticated
  using (store_id = public.current_store_id()
         and is_active and show_on_site and deleted_at is null);
```

## Contato

**Felipe Duarte** · [LinkedIn](https://www.linkedin.com/in/SEU-PERFIL) · [GitHub](https://github.com/FelipeDuartte)

Acesso ao código para avaliação técnica: sob pedido.
