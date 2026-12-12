---
id: service-internshipgradecalculator
title: Service — InternshipGradeCalculator
description: Contrato técnico das notas de supervisor, relatório, apresentação e resultado consolidado.
type: technical-reference
status: implemented
visibility: public
tags: sge/services, sge/avaliacao, sge/calculos
related: migration-11-internship-types, migration-18-supervisor-evaluations
source_refs: https://github.com/sge-suite/sge/blob/master/app/Support/InternshipGradeCalculator.php, https://github.com/sge-suite/sge/blob/master/app/Actions/UpdateAdvisorGrades.php
---
Componente de cálculo que recebe as regras congeladas no estágio, os dez conceitos da avaliação aprovada e as notas lançadas pelo orientador. Retorna as contribuições e, quando completas, a nota consolidada. O orientador lança as notas de relatório e apresentação; os valores são validados e salvos com a autoria do vínculo.

## Fórmulas

```text
supervisor_grade = round(sum(valor(conceito_1..10)) / 10, 1)
consolidated_grade = round(supervisor_grade + report_grade + presentation_grade, 1)
```

Cada valor de conceito já está na escala do peso do supervisor. Relatório e apresentação também são informados diretamente entre zero e seu peso. Os três pesos aceitam valores inteiros de **0 a 10** (somando exatamente 10); peso zero produz contribuição zero, dispensa a nota correspondente e não gera divisão por zero. O serviço retorna consolidação nula enquanto faltar contribuição de peso positivo.

O método `previewSupervisorGrade(array $rules, array $criteriaValues)` compartilha a mesma resolução de conceitos e arredondamento de `calculate()` para exibir a média ao vivo no formulário de avaliação do supervisor antes do envio.

## Erros de domínio

- pesos ausentes, negativos ou cuja soma não seja 10;
- mapa de conceitos incompleto, fora da ordem/limite aprovado ou com chave desconhecida;
- avaliação com menos ou mais de dez critérios;
- nota de orientador negativa, com mais de uma casa ou acima do peso;
- tentativa de calcular supervisor a partir de avaliação não aprovada.

Não existe nota mínima configurada. O serviço não decide aprovação acadêmica enquanto essa regra não estiver declarada no snapshot do tipo.

## Referências

- [Migration 11 — internship_types](doc:migration-11-internship-types)
- [Migration 18 — supervisor_evaluations](doc:migration-18-supervisor-evaluations)
