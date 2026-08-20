# AI Extraction Contract

The model receives:

1. Current user message
2. Current date
3. Known fields
4. Known equipment
5. Known products
6. Extraction rules

The model returns structured data only.

## Supported Event Types

- PURCHASE
- MATERIAL_USAGE
- FUEL_USAGE
- HARVEST
- MAINTENANCE

## Conceptual Response

{
  "events": [],
  "clarifications": []
}

Each event contains:

- type
- date
- product
- field
- equipment
- quantity
- unit
- unitPrice
- totalCost
- currency
- description
- confidence
- missingFields

All properties that are unknown must be null.

Never invent missing information.

## Unit Normalization

Normalize:

- тонна
- тон
- т
- ton
- tons

to kilograms internally.

Example:

10 tons → 10000 kg

Normalize:

- літр
- літри
- л
- liters

to liters.

Normalize money to numeric values and explicit currency.

Example:

38.5к грн → 38500 UAH

## Entity Resolution

Known entities should be provided to the model.

Example equipment:

- John Deere 6155
- John Deere 8335R
- Claas Lexion 770

If "John Deere" matches multiple entities, the event must not select one arbitrarily.

It should request clarification.

## Confidence

Confidence should represent extraction certainty.

Low confidence must create a warning in the UI.

Confidence must not be used as the only correctness mechanism.

Database validation is still mandatory.

## Never Infer Unsupported Facts

Example input:

> Внесли 5 тонн добрива.

Do not infer:

- fertilizer type
- field
- price

Return them as missing.
