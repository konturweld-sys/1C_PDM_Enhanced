# PDM transactional Outbox producer — implementation increment 1

> **Исторический документ отдельного инкремента.** Описание отражает исходный этап проектирования producer, а не полный текущий объём реализации. Актуальный код `main` уже включает оба PDM Outbox EventType (`RegisterEntityRequested` и `ItemSnapshotPublished`), подтверждённую публикацию, EOR Consumer и сохранение соответствий. Текущая сквозная архитектура описана в [документации интеграции](https://github.com/konturweld-sys/1C_Document/blob/main/Интеграции/Фактическая-архитектура-PDM-EOR-ERP.md).

Status: historical design increment; its implementation has been integrated into `main` and extended by the current PDM Outbox Dispatcher and EOR Consumer. The old branch/merge readiness statement below is not the current project status.

## Scope

This increment creates exactly one `RegisterEntityRequested` event for a PDM nomenclature item and stores the complete immutable envelope in the existing `ПДМ_OutboxИнтеграции` register in the same transaction as the catalog write.

The `ПриЗаписи` extension handler no longer opens a RabbitMQ connection or publishes a message. Delivery is a separate concern and will be implemented by the Outbox dispatcher.

## Identity and version

- `SourceObjectId` is the lowercase UUID of the PDM catalog reference, not an EOR `EntityId`.
- `SourceSystemInstance` is the exact `КодЭкземпляра` value registered for this PDM instance in EOR.
- `EntityType` is the stable type code `Nomenclature`; the EOR consumer must resolve it to the corresponding EOR `ТипыСущностей` reference.
- The first requested version is `1`. PDM remains the owner of subsequent `EntityVersion` values.
- `EntityId` is deliberately empty in the registration request. Only EOR may assign it, and PDM fills it after processing `EntityRegistrationConfirmed`.

## Configuration

The existing RabbitMQ settings register gains `SourceSystemInstance` (50 characters). The current binary form does not expose this new field yet; the exported server procedure is provided for controlled setup:

```bsl
ПДМ_ИнтеграцияRabbitMQ.ПДМ_УстановитьSourceSystemInstance("EXACT_EOR_INSTANCE_CODE");
```

Use the exact code from the EOR `ЭкземплярыСистем.КодЭкземпляра` entry for this PDM instance. Do not use a display name, host name, or a guessed value.

Until this setting is populated, the producer fails closed and the catalog write is rolled back; it does not silently create an unrouteable registration event.

## Transaction and idempotency

1. The catalog `ПриЗаписи` hook executes inside the platform write transaction.
2. The producer verifies an active transaction and a configured source instance.
3. It looks for an existing `RegisterEntityRequested` row with the same `SourceSystemInstance + SourceObjectId`.
4. If one exists in any delivery state, its original `MessageId` is returned and no second registration request is created.
5. Otherwise the producer builds the envelope, calculates SHA-256 over the exact UTF-8 bytes of the serialized immutable JSON, and writes one Outbox row.
6. No network call is made in the catalog write transaction. A failure to write Outbox aborts the catalog write, preserving atomicity.

The immutable `EnvelopeJson` and its `EnvelopeHash` are retained for retries. A later edit to the PDM item does not mutate an already queued registration request; after EOR confirmation, PDM will publish the current full snapshot with the assigned `EntityId`.

## Envelope

The emitted message follows `Integration/Schemas/v1/RegisterEntityRequested.schema.json`:

- `MessageType = RegisterEntityRequested`
- `SchemaVersion = 1.0`
- `Payload.SourceObjectId`
- `Payload.EntityType = Nomenclature`
- `Payload.EntityVersion = 1`
- `Payload.InitialSnapshot` — output of the existing full nomenclature snapshot builder.

`MessageId`, `CorrelationId`, and the root `CausationId` are generated once and stored in the immutable envelope.

## Verification required on the test infobase

1. Run `ПДМ_ИнтеграцияRabbitMQ.ПДМ_ПроверитьSHA256()`; expected result: `Истина`.
2. Configure the exact EOR source instance code using the procedure above.
3. Create a nomenclature item. Confirm the catalog item and exactly one Outbox row commit together.
4. Confirm the Outbox row has `EventType=RegisterEntityRequested`, `EntityId` empty, `EntityVersion=1`, `DeliveryState=Pending`, a 36-character MessageId, a 64-character lowercase SHA-256, and valid envelope JSON.
5. Edit the same item repeatedly. Confirm no second registration request is created and the original `MessageId`, JSON, and hash remain unchanged.
6. Force an Outbox write failure in an isolated test database. Confirm the catalog write rolls back.
7. Run the same write with an empty `SourceSystemInstance`. Confirm fail-closed behavior and no catalog row without its registration request.
8. Confirm that a data-exchange load (`ОбменДанными.Загрузка`) bypasses the producer, as before.

These are execution checks, not yet claimed as passed: this repository connection can update GitHub files but cannot run the 1C Configurator or execute against the PDM infobase.
