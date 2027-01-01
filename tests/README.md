# Tests

Run the local backend contract and provider-proxy tests from the repository root:

```powershell
python -m unittest discover -s tests -v
```

The provider-proxy tests start fake endpoints on loopback; they do not make external requests or require credentials. Tests cover request validation, unconfigured-service behavior, HTTPS configuration, document-context forwarding, redirect credential protection, and research fail-closed behavior. Browser interaction and authentication, billing, and real web-search tests are not yet automated.
