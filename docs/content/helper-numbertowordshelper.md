---
id: helper-numbertowordshelper
title: Helper — NumberToWordsHelper
description: Conversão determinística de números e valores em reais para texto por extenso.
type: technical-reference
status: implemented
visibility: public
tags: sge/helpers, sge/documentos, sge/formatacao
related: helper-currencyhelper, migration-16-generated-documents
source_refs: https://github.com/sge-suite/sge/blob/master/app/Helpers/NumberToWordsHelper.php
---
## Responsabilidade

Centralizar a escrita em português de números usados nos documentos. A implementação usa `Brick\Math\BigDecimal` para o valor monetário e `Illuminate\Support\Number` para escrever números. Não decide cláusulas, não consulta banco e não formata valores para persistência.

| Método | Entrada | Saída |
| --- | --- | --- |
| `cardinal()` | inteiro não negativo | número por extenso em português, como `cento e vinte`. |
| `brl()` | `string`, `int` ou `Brick\Math\BigDecimal` não negativo | valor completo, como `mil e duzentos reais e cinquenta centavos`. |

`brl()` fornece o texto de `${ESTAGIO_BOLSA_EXTENSO}` e `${ESTAGIO_AUXILIO_TRANSPORTE_EXTENSO}`; [`CurrencyHelper`](doc:helper-currencyhelper) formata os respectivos valores. As cláusulas são fixas em templates distintos com ou sem remuneração.

## Implementação atual

- `cardinal()` rejeita inteiros negativos e delega a escrita para `Number::spell()`; se a conversão falhar, lança `RuntimeException`.
- `brl()` normaliza a entrada com `BigDecimal::of()` e `toScale(2)`, sem arredondar valores que tenham fração menor que um centavo.
- o locale de `Number::spell()` é o locale global configurado em `AppServiceProvider` por `Number::useLocale(config('app.locale'))`; o ambiente atual utiliza `pt_BR`.
- valores monetários negativos, inválidos ou com mais de duas casas decimais são rejeitados com `InvalidArgumentException`.
- `currencyPart()` aplica singular/plural de `real` e `centavo`; `brl()` omite a parcela igual a zero, exceto para o total `zero reais`.

## Regras

- usar `Number::spell()` com o locale global configurado no `AppServiceProvider` — atualmente `pt_BR` — e tratamento explícito de reais e centavos;
- receber valores monetários como `string`, `int` ou `BigDecimal`, nunca como `float`;
- normalizar valores com escala exata de duas casas, rejeitando entradas que exigiriam arredondamento;
- omitir a parcela igual a zero quando houver apenas reais ou apenas centavos; o valor total zero é `zero reais`;
- lançar `InvalidArgumentException` para negativos e entradas inválidas;
- tratar zero, um real, um centavo, negativos e valores sem centavos nos testes;
- não criar texto jurídico: as cláusulas pertencem ao DOCX escolhido.

## Checklist

- [x] Definir uso nas variáveis monetárias por extenso.
- [x] Implementar `cardinal()` e `brl()`.
- [x] Expor `numberToWords()` e `brlToWords()` em `app/helpers.php` para leitura em Blade.
- Cobrir plurais, zeros, centavos e entradas inválidas com testes unitários (implementação concluída; lacuna apenas de teste unitário em `tests/Unit/`).
- [x] Confirmar disponibilidade da extensão `intl` no ambiente de desenvolvimento.
- Confirmar disponibilidade da extensão `intl` na imagem/ambiente de produção.

## Relacionamentos

- [CurrencyHelper](doc:helper-currencyhelper)
- [Documentos gerados](doc:migration-16-generated-documents)
