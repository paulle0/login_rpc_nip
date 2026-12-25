# Login RPC NIP

The following commands should append the nostr rpc nip to communicate for a nostr login.

## Commands

### `get_profile`

Description: Requests profile for login.

Request:
```yaml
{
    "method": "get_profile",
    "params": {
        "pub": "<hex pubkey>", // hex pubkey for which Profile should be fetched
    }
}
```

Response:
```yaml
{
    "result_type": "get_accounting_ledger_by_naddr",
    "result": {
        "event": <Accounting ledger event (kind 37701) that has matching naddr to request> // accounting ledger-event
    }
}
```

Errors:
- `ERROR`: Error with error message.
