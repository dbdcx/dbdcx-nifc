<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo/banner-dark-theme.svg">
    <img src="logo/banner-light-theme.svg" alt="dbdcx" width="180">
  </picture>
</p>
<p align="center"><strong>NIFC: U.S. Wildfires</strong></p>

---

A [dbdcx](https://github.com/dbdcx/dbdc-extension-sdk) extension. The current wildfires of the United States and their
perimeters, from the National Interagency Fire Center. [More](docs/nifc.md).

```sql
SELECT * FROM nifc_fire_incidents(ARRAY[-125.0, 24.0, -66.0, 50.0]) LIMIT 10
```

```sh
bazel build //:nifc   # bazel-bin/nifc.wasm
bazel test //...
```

`dbdcx.yaml` declares the extension. A tag `v<version>` publishes a signed release, with the workflow of the SDK.
