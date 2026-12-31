# extremo-external-proto

**Open gRPC / Protocol Buffer specification for the Extremo external partner API.**

This repository is the source of truth for the **public, externally-published** surface of the Extremo booking platform — the API that partners call. It is published as an open spec under **Apache-2.0**.

A **partner** is the tenant (the shop) itself, integrating its own systems with Extremo, not a separate third party. The partner's customers are members of the partner's own system.

> Status: **early / v1 in progress.**

[API reference](http://3corp.jp/extremo-external-proto/)

## Why a separate repo

The Extremo internal protos live in a private monorepo. The external API is deliberately carved out here because:

1. **Anti-corruption boundary.** This module has **no dependency on internal proto modules**, so internal types cannot be imported from these files — `buf build` fails on an unknown import. Internal database shapes (foreign keys, soft-delete flags, audit timestamps, nested internal relations) can never leak into the public contract. The boundary is a CI-enforced invariant, not a convention.
2. **Open spec.** Partners can read the entire contract from one public repo, and Extremo ships the reference implementation (the "open core" / open-protocol playbook).
3. **Independent stability.** `buf breaking` on this repo checks the external API's v1 compatibility (report-only until v1 is released).

The external surface is **authenticated** (per-tenant API key + scopes) and distinct from the internal anonymous `public/` booking-page services.

## Authentication

Send the shop's API key as a bearer token in the `authorization` metadata of every call. Keys start with `extk_` and are issued from the admin panel.

```bash
grpcurl -H "authorization: bearer extk_..." \
  -d '{"tenant_id": 1}' \
  api.example.com:443 extremo.api.external.tenants.v1.TenantService/GetTenant
```

A missing or invalid key returns `UNAUTHENTICATED`, and a key without the scope an RPC needs returns `PERMISSION_DENIED`.

## Scopes

Each API key is granted a subset of these scopes; every RPC checks the scope it needs.

| Scope | Grants |
|-------|--------|
| `service.read` | Read the tenant's service catalog |
| `tenant.read` | Read the tenant's public profile |
| `availability.read` | Read computed booking availability |
| `book.read` | Read the tenant's bookings |
| `book_event.read` | Read the booking change feed |
| `book.create` | **Create** a booking for a consumer (`CreateBooking`) |
| `book.update` | **Mutate** a booking (`UpdateBooking` / `CancelBooking`), and record the consumer's visit (`RecordBookingVisit` / `UndoBookingVisit`) |
| `book.moderate` | **Decide** on a booking as the shop (`AcceptBooking` / `RejectBooking` / `NoShowBooking`) |
| `consumer.read` | Read the tenant's consumers |
| `consumer.write` | Register, update and deactivate the tenant's consumers |
| `service.create` | **Create** a service (`CreateService`) |
| `service.update` | **Change** services and their images (`UpdateService` / `ReorderServices` / the service image RPCs) |
| `tenant.update` | **Change** the shop's settings, profile, address, theme and images |
| `role.read` | List the staff members who can take shifts (`ListStaff`) |
| `attendance.read` | Read staff shifts and their breaks (`ListAttendances`) |
| `attendance.create` | **Create** a shift (`CreateAttendance`) |
| `attendance.update` | **Change** a shift's time, title and breaks |
| `attendance.reassign` | **Move** a shift to another staff member (with `attendance.update`) |
| `attendance.delete` | **Delete** a shift (`DeleteAttendance`) |

Booking **writes** (`book.create` / `book.update`) let a partner create, reschedule, and cancel bookings on a consumer's behalf: register the consumer through `ConsumerService` first, then `CreateBooking` takes its `consumer_id`, validates the slot against the tenant's schedule (capacity, staff, business hours, and 30 minutes' notice), and returns the booking. A slot rejection carries a `google.rpc.ErrorInfo` whose `reason` is a `BookingConflictReason` name. Supply an `idempotency_key` to make retries safe, and echo a booking's `updated_at` as `expected_updated_at` on `UpdateBooking` for optimistic concurrency (a mismatch returns `ABORTED`). Consumer contact details are never echoed back in a `Booking` — PII stays server-side.

The shop records a consumer's visit in up to three steps: arrived, in service, finished. `RecordBookingVisit` records one and `UndoBookingVisit` takes back the last one, on a `RESERVED` or `ORDERED` booking from 12 hours before its start. Send the three times you read as `seen`; if the visit changed since, the answer is `ABORTED` and nothing is written. A visit does not change `updated_at`, so follow it with `ListBookingEvents` (an `UPDATED` event). While a visit is recorded, the booking cannot be canceled, marked as a no-show or moved to a start more than 12 hours away.

Consumer ids were reissued when consumers became each tenant's own records: a `Consumer.id` (or a `Booking.consumer_ids` entry) stored before that change may name no consumer or a different one. Look each consumer up again with `ListConsumers` (by `external_id`) or `CreateConsumer` (same contact, which returns the existing consumer) and store the new id.

The shop management RPCs (`ServiceService` writes, `TenantService` writes, `StaffService`, `AttendanceService`) do what the admin UI does. An update changes only the fields set in the request: a field left unset keeps its value, and a field set to `false`, `0` or `""` takes that value. The shop management RPCs return these codes:

| Situation | Code |
|-----------|------|
| An id that does not exist, belongs to another tenant, or belongs to another parent (an image of another service, a break of another shift) | `NOT_FOUND` |
| A missing or invalid value (an empty name, an end before its start, a shift outside business hours, a file that is not an image) | `INVALID_ARGUMENT` |
| An `UpdateAttendance` setting `staff_id` while another request moved the same shift to another staff member, or an `UpdateTenantAddress` while another request changed the address during the map lookup | `ABORTED` |
| A missing scope | `PERMISSION_DENIED` |
| A missing or invalid API key | `UNAUTHENTICATED` |
| Too many requests | `RESOURCE_EXHAUSTED` |

Give a consumer-facing system a key **without** `book.moderate` and without the shop management scopes (`service.create` / `service.update` / `tenant.update` / `role.read` / the `attendance.*` scopes): accepting, rejecting and recording no-shows are the shop's decisions, as is managing the menu, the staff shifts and the shop's settings. A key cannot tell one consumer from another, so the partner's own server must check that the signed-in consumer owns a booking before it reads, changes or cancels it.

## Layout

```
extremo/
├── msg/external/v1/        # Public DTOs (Service, Booking, TenantProfile, AvailabilitySlot, Staff, Attendance, enums)
└── api/external/<svc>/v1/  # External services, served over gRPC (the google.api.http routes in the protos are not served)
```

Generated SDKs:

```
externalgo/        # Go
```

TypeScript and Dart SDKs are not generated yet; generate them from these protos with your own `buf` setup.

## Generate

Requires `buf` and `go` (provided by the bundled nix flake via direnv):

```bash
direnv allow      # first time
make lint         # buf lint + build
make protocol     # generate Go and docs/index.html
```

## Consume

Go:

```bash
go get github.com/threecorp/extremo-external-proto@latest
```

```go
import extsvc "github.com/threecorp/extremo-external-proto/externalgo/extremo/api/external/services/v1"
```

(A Buf Schema Registry module — `buf.build/threecorp/extremo-external` — and Ruby / Python SDKs are planned.)

## License

[Apache-2.0](./LICENSE).
