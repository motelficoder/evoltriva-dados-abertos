# EVOLTRIVA — base aberta de produtos (Open Food Facts)

Este repositório contém **somente** a base de produtos de marca usada dentro do app EVOLTRIVA
(`marcas_br.json`). O código do app não faz parte deste repositório.

## Origem e licença

Dados adaptados de **© Open Food Facts contributors** — https://world.openfoodfacts.org/

- A base é disponibilizada sob a **Open Database License (ODbL) 1.0**:
  https://opendatacommons.org/licenses/odbl/1-0/
- Os conteúdos individuais estão sob a **Database Contents License (DbCL) 1.0**:
  https://opendatacommons.org/licenses/dbcl/1-0/
- Origem: https://huggingface.co/datasets/openfoodfacts/product-database/tree/e125d16e2a7b45de87346057faab47d0b4f4df20
  (extração de 18/12/2026).
- Os dados são colaborativos e podem ter erros ou estar desatualizados. O projeto Open Food Facts
  não certifica este recorte. Confira sempre o rótulo da embalagem.

## O que foi alterado em relação à base original

1. Recorte: produtos com a etiqueta de venda no Brasil (`en:brazil`, inclui importados), com nome
   e calorias, que passaram por uma triagem automática de energia e macronutrientes.
2. Nomes de campos adaptados, unidades de micronutrientes convertidas (g → mg ou µg) e códigos
   de barras normalizados. Energia calculada de kJ quando faltavam as kcal (kJ ÷ 4,184).
3. Removidos: produtos com código de barras repetido, nomes em alfabetos não latinos, energia
   acima de 950 kcal por 100 g/ml e somas de macronutrientes impossíveis.
4. Porções de exatamente 100 g/ml foram descartadas (geralmente são só a base da tabela).

## Formato de `marcas_br.json`

```
{ "fonte": "...", "alimentos": [ { "id": "off-<código>", "n": "<nome>", "b": "<marca>",
  "g": "<código de barras>", "u": "ml" (só quando os valores são por 100 ml),
  "p": [["Porção do rótulo", 30.0]], "v": { "energy_kcal": 123.0, "protein_g": 4.5, ... } } ] }
```

Os valores de `v` são por 100 g (ou por 100 ml quando `u` = `ml`). Chave ausente = informação não
disponível (não é zero).

Qualquer uso desta base derivada deve manter esta atribuição e a mesma licença (ODbL 1.0).
