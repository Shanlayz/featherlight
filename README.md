# Featherlight · Windows backup

Private archive of `featherlight.wasm`, attributed to **a9eel** in the accompanying Discord post. The uploaded component is unmodified. Source code, a redistribution license and the native library were not included.

**Incomplete backup:** The component references [featherlight-0.3.1.dll](https://raw.githubusercontent.com/9at00/featherlight/main/library/featherlight-0.3.1.dll). Both that link and [the original repository](https://github.com/9at00/featherlight) returned 404 on December 31, 2026. The plugin has not been run or audited.

## Recovering an existing installation

In Sunbird, open **Plugins → Open Plugins Folder**, go up one directory, then open `native`. Look for the exact file below. Keep an independent backup before uninstalling or clearing Sunbird data.

```text
848e6f5dd10e27d34a907a94769be57a4f7522a102d24eb091cf33090184dfdd.dll
```

Sunbird checks the cached DLL's SHA-256 before attempting a download. Only use native code you trust. The hash identifies the expected file; it does not verify safety.

| File | SHA-256 |
| --- | --- |
| Uploaded WASM | `2e871ceb664c11795a207c8ecd6bbbb540cc1ba7277d152d51ab457d23423d61` |
| Required DLL (missing) | `848e6f5dd10e27d34a907a94769be57a4f7522a102d24eb091cf33090184dfdd` |
