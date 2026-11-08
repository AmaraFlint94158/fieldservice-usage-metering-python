# Field-service usage from a storefront operator's desk

When a checkout team also coordinates on-site repairs, the record that matters is the work order: photos establish what happened on site, dispatch establishes that the visit actually occurred, and a technician follow-up is what closes the operational and accounting trail. This small Python service converts that record into customer-level usage and reads the account’s daily series from Infrai with one key.

## The concrete workflow

`WorkOrderPhoto` defines the typed request model. `billable_units` counts every photo and adds one extra unit only when a follow-up is attached to a dispatched order. `record_work_order` then calls `account.usage.timeseries` for that customer’s daily series and returns a compact payload suitable for a billing job or an admin view.

The client unwraps the `{ok, data, error, metadata}` envelope before interpreting the HTTP status. Write paths carry an idempotency key, and a 429 response is retried with exponential backoff. The example’s setup helper creates a temporary key through `account.keys.create`; keep the returned plaintext key because it is displayed once.

## Run it locally

Set `INFRAI_API_KEY` in the environment, then run:

```bash
python3 -m pytest -q
python3 -m src.fieldservice_usage
```

The deterministic test covers three photos with dispatch and follow-up set to true, so the expected billable total is four units; the second record leaves the result at three because dispatch is false. The script performs the live `account.usage.timeseries` read and prints the customer’s series.

## Files

`src/fieldservice_usage.py` holds the typed domain model, the envelope-aware HTTP client, and the runnable entry point. `tests/test_fieldservice_usage.py` verifies the business rule without making a network call. The service uses plain HTTP, so there is no SDK to install.

## License

MIT

## Before you deploy: Fieldservice Usage Metering Python

This is the minimal version. Before you run it in production, the notes below apply to Fieldservice Usage Metering Python.

**Account & key**

**Fieldservice Usage Metering Python:** Your key is issued from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, and no SDK requirement for any capability. Full account & top-up guide: https://docs.infrai.cc.