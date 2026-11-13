---
schema_version: 1
class: architecture
title: Архитектура (arch)
resource_kinds: [cmp, contract, db, service, system, doc]
risk_read: auto
risk_draft: auto
risk_branch_code: auto
risk_side_effect: policy
risk_side_effect_prod: approval
risk_merge: approval
compensation: optional
gates: [gate2, gate3, gate4]
dod: [arch]
skills: [gate-in-mr, rebase-mr, remark-channel, lease-lost]   # рецепты шагов — SDD/skills/<name>.md
evidence: [journal, adr]
lease_ttl_s: 1800
---

# Профиль класса задач: Архитектура (arch)

> Загружается на Phase 0 (intake) по типу спеки.
> Машинно проверяется (`sdd validate`, координация): `resource_kinds`, `lease_ttl_s`, `dod` (↔ секции DoD).
> Риск-политика, `gates`, `evidence` и текст ниже — инструкция агенту, не enforce'ится кодом.
> Бюджет: ≤ 1 500 токенов.

## Когда применять
Решение, меняющее границы компонентов, контракты, хранилища или принципы. Основной артефакт — ADR и реестр ресурсов.

## Риск-классы действий
- Черновики ADR, диаграммы — автоматически.
- Изменение реестра ресурсов (новые/deprecated) — в том же MR, ревью техлида.
- Кода нет; дочерние `dev`/`devops` спеки порождаются по Migration Path.

## Обязательные шаги
1. `impact()` по затрагиваемым ресурсам — по желанию (граф не пересобирается сам).
2. После принятия ADR — `emit decision` с `resources`, чтобы in-flight сессии получили сигнал через `changes()`.
3. ADR append-only: изменилось решение — новый ADR с `Supersedes`.

## Типичные ошибки
- Решение описано в plan.md, а не в ADR — `history()`/`why()` его не увидят.
