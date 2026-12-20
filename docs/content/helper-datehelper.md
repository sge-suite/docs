---
id: helper-datehelper
title: Helper — DateHelper
description: Formatação de datas e horários com timezone configurado na aplicação.
type: technical-reference
status: implemented
visibility: public
tags: sge/helpers, sge/formatacao, sge/data
related: helper-funcoes-globais, providers
source_refs: https://github.com/sge-suite/sge/blob/master/app/Helpers/DateHelper.php
---
## Responsabilidade

Classe final para apresentação de `string|DateTimeInterface|null`. Toda data não nula passa por `Carbon::parse()` e é convertida para `config('app.timezone')`.

| Método                  | Formato/resultado                                         |
| ----------------------- | --------------------------------------------------------- |
| `format()`              | `D de MMMM de YYYY`, por exemplo `10 de janeiro de 2024`. |
| `formatShort()`         | `DD/MM/YYYY`.                                             |
| `formatWeekday()`       | Dia da semana por extenso com inicial maiúscula.          |
| `formatRelative()`      | `diffForHumans()`, relativo ao momento atual.             |
| `formatDateTime()`      | `d/m/Y às H:i`.                                           |
| `formatMonthYear()`     | `MM/YYYY`.                                                |
| `formatMonthYearFull()` | `MMMM YYYY` com título em português.                      |
| `isAdult()`             | Verifica se a pessoa tem 18 anos ou mais na data de referência (`CarbonImmutable`, timezone da app). |
| `minimumAgeDate()`      | Calcula a data exata em que a pessoa completa a idade mínima (padrão `16` anos). |
| `hasMinimumAgeOn()`     | Valida se a pessoa tem a idade mínima na data informada (usado por `InternshipMinimumAge` contra a `planned_start_date`). |
| entrada `null` ou em branco (`blank()`) | `-` em todos os métodos (evitando que strings vazias ou só de espaços sejam interpretadas como `now()`). |

## Cuidados

- `formatRelative()` depende do relógio atual; testes devem congelar o tempo quando necessário.
- O timezone é o da configuração da aplicação, não necessariamente o timezone da string de entrada.
- `formatMonthYearFull()` usa `Str::title()` após `isoFormat()`.
- Não usar o helper para cálculos de prazo do domínio; usar Carbon/serviço de regra e formatar apenas na saída.

## Checklist

- [x] Implementar os sete formatos.
- [x] Tratar `null` com placeholder `-`.
- [x] Aplicar timezone configurado (`APP_TIMEZONE=America/Sao_Paulo` e `APP_LOCALE=pt_BR` já estão configurados).
- [x] Expor funções correspondentes em `app/helpers.php`.
- Testar `DateTimeImmutable` e conversão de UTC para `America/Sao_Paulo` (lacuna de teste unitário direto).
- Adicionar testes para mês por extenso, relativo, entrada inválida e mudança de timezone (lacuna de teste unitário direto).
- [x] Configurar locale de `Carbon` com `APP_LOCALE=pt_BR` e timezone `America/Sao_Paulo`.

## Relacionamentos

- [Funções globais](doc:helper-funcoes-globais)
- [Providers](doc:providers)
