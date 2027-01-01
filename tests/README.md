# Tests

Run the local backend contract and provider-proxy tests from the repository root:

```powershell
python -m unittest discover -s tests -v
```

The provider-proxy test starts a fake OpenAI-compatible endpoint on loopback; it does not make external requests or require credentials. These tests cover request validation, unconfigured-service behavior, provider forwarding, and research fail-closed behavior. Browser interaction and authentication, billing, and real web-search tests are not yet available.
