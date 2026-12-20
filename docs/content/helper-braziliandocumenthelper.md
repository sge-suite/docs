---
id: helper-braziliandocumenthelper
title: Helper — BrazilianDocumentHelper
description: Formatação de CPF e CNPJ brasileiros a partir de valores normalizados.
type: technical-reference
status: implemented
visibility: public
tags: sge/helpers, sge/documentos, sge/formatacao
related: cast-cpfcast, helper-digitshelper, helper-funcoes-globais
source_refs: https://github.com/sge-suite/sge/blob/master/app/Helpers/BrazilianDocumentHelper.php
---
## Responsabilidade

Formata CPF, CNPJ e valores cuja natureza depende da quantidade de dígitos. Não valida dígitos verificadores: validação de CPF na fronteira de persistência continua em [`CpfCast`](doc:cast-cpfcast) ou no validator apropriado.

| Método | Comportamento |
| --- | --- |
| `normalizeCnpj(string $value): string` | Normaliza CNPJ (numérico ou alfanumérico) removendo máscara/separadores e padronizando letras em maiúsculas. |
| `formatCpf()` | Formata 11 dígitos como `000.000.000-00`; entrada inválida é preservada. |
| `formatCnpj()` | Formata 14 caracteres (CNPJ numérico ou alfanumérico) como `00.000.000/0000-00`; entrada inválida é preservada. |
| `formatCpfCnpj()` | Escolhe CPF/CNPJ pelo tamanho; entrada vazia vira `-`. |

## Checklist

- [x] Implementar CPF, CNPJ (incluindo alfanumérico), normalização e escolha automática por tamanho.
- [x] Reutilizar [DigitsHelper](doc:helper-digitshelper).
- [x] Expor fachadas globais equivalentes.
- Cobrir valores mascarados e tamanhos inválidos em testes unitários diretos (implementação concluída; lacuna apenas de teste unitário em `tests/Unit/`).

## Relacionamentos

- [Helper — DigitsHelper](doc:helper-digitshelper)
- [Funções globais](doc:helper-funcoes-globais)
- [CpfCast](doc:cast-cpfcast)
