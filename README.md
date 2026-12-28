# fusion-model

The shared resource schema for the [fusion](https://github.com/jrosco/fusion) infrastructure
engine.

Defines the `Resource` type, the `Stamped` wire view (`{id, provider, config}`), and the
`stamp()` helper that turns a typed resource into what the engine carries across the
process boundary. Providers and app-configs both depend on this package; the engine
itself does **not** — it treats resources as opaque JSON.

```blood
model.stamp(model.Resource.Bucket { name: "my-bucket", reg: "ap-southeast-2" })
// -> Stamped { id: "bucket:my-bucket", provider: "aws", config: "{...}" }
```

Written in [Blood](https://github.com/anomalyco/blood).