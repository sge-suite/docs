---
id: helper-currencyhelper
title: Helper — CurrencyHelper
description: Formatação de valores monetários usando locale e moeda configurados.
type: technical-reference
status: implemented
visibility: public
tags: sge/helpers, sge/formatacao
related: helper-funcoes-globais, providers, helpers
source_refs: https://github.com/sge-suite/sge/blob/master/app/Helpers/CurrencyHelper.php
---
## Responsabilidade

Classe final com métodos estáticos para formatar moeda usando `Illuminate\Support\Number::currency` e `Brick\Math\BigDecimal`.

| Método      | Entrada | Saída                                                              |
| ----------- | ------- | ------------------------------------------------------------------ |
| `format(int \| float \| null $value, string $currency = 'BRL', ?string $locale = 'pt_BR')` | número, `null`, código ISO e locale | string formatada; `null` vira zero e falha do formatter vira string vazia. |
| `formatDecimal(string $value)` | string decimal arbitrária | string `R$\u{00A0}X.XXX,XX` usando `BigDecimal::toScale(2, RoundingMode::HalfUp)` (sem lançar exceção para >2 casas decimais). |

Exemplo esperado em `pt_BR`: `formatCurrency(1234.5)` → `R$ 1.234,50`, conforme o formatter do Laravel.

## Decisões

- O padrão é BRL/`pt_BR`.
- O locale pode ser sobrescrito por chamada.
- O `AppServiceProvider` também configura locale e moeda globais.
- O helper é apenas de apresentação; não deve converter valor para centavos nem persistir dinheiro.

## Checklist

- [x] Implementar `format()` com `Number::currency`.
- [x] Tratar `null` como zero.
- [x] Expor `formatCurrency()` em `app/helpers.php`.
- [x] Retornar `''` quando `Number::currency()` retorna `false`.
- [x] Adotar formato decimal de 2 casas nos campos monetários do domínio (`grant_value`, `transportation_allowance`).
- Cobrir o helper diretamente com testes unitários em `tests/Unit/` para BRL, locale alternativo, zero, negativo e `null` (implementação concluída; lacuna apenas de teste unitário direto).

## Relacionamentos

- [Funções globais](doc:helper-funcoes-globais)
- [Providers](doc:providers)
- [Helpers](doc:helpers)
