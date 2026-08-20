# POC Scope

## In Scope

The POC supports five core operational event types.

### 1. Purchase

Example:

> Купили 15 тонн карбаміду по 38 500 грн за тонну.

Expected effect:

- create purchase event
- increase inventory
- create expense

### 2. Material Usage

Example:

> На поле 7 внесли 6 тонн карбаміду.

Expected effect:

- create field operation
- decrease inventory
- link operation to Field 7

### 3. Fuel Usage

Example:

> John Deere 6155 заправили на 220 літрів дизелю.

Expected effect:

- create fuel transaction
- decrease diesel inventory
- link transaction to equipment

### 4. Harvest

Example:

> З поля 12 зібрали 32 тонни пшениці.

Expected effect:

- create harvest event
- increase wheat inventory
- link result to field

### 5. Maintenance

Example:

> На Claas поміняли ремінь за 12 500 грн, робота 3 000.

Expected effect:

- create maintenance event
- create expense
- link event to equipment

---

## One Message Can Contain Multiple Events

Example:

> Сьогодні купили 15 тонн карбаміду по 38500, на поле 7 внесли 6 тонн, John Deere заправили на 220 літрів дизелю і на Claas поміняли ремінь за 12500, робота 3000.

The system should detect four separate operations.

---

## AI Must Not Guess

If the user writes:

> Заправили John Deere на 200 літрів.

and the farm contains:

- John Deere 6155
- John Deere 8335R

the system must ask the user which machine they mean.

If required information is missing, AI should mark it as missing instead of inventing values.

---

## Confirmation

AI-extracted events are ALWAYS drafts.

User must see:

- detected event type
- field
- equipment
- product
- quantity
- units
- money
- date
- confidence / warnings

before confirming.

Only confirmed events modify farm data.

---

## Out of Scope

Do NOT implement:

- voice input
- IoT
- GPS
- native mobile application
- BAS integration
- accounting integrations
- document OCR
- PDF parsing
- marketplace
- weather
- forecasting
- autonomous recommendations
- authentication
- multiple organizations
- roles and permissions
- cloud deployment
- real payment processing
- grain pricing
- procurement comparison

This is intentionally a small POC.
