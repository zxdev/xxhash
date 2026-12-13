<!-- markframe:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/hero.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/hero-light.svg"/><img src="./brand/readme/hero.svg" width="100%" alt="xxhash -- 64-bit xxHash in Go, zero imports at all."/></picture>
</p>

<p align="center">
  <a href="#api"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-api.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-api-light.svg"/><img src="./brand/readme/nav-api.svg" alt="API"/></picture></a>&nbsp;
  <a href="xxhash.go"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-source-xxhash-go.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-source-xxhash-go-light.svg"/><img src="./brand/readme/nav-source-xxhash-go.svg" alt="Source (xxhash.go)"/></picture></a>&nbsp;
  <a href="https://pkg.go.dev/github.com/zxdev/xxhash"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-pkg-go-dev.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-pkg-go-dev-light.svg"/><img src="./brand/readme/nav-pkg-go-dev.svg" alt="pkg.go.dev ↗"/></picture></a>&nbsp;
  <a href="LICENSE"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-license.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-license-light.svg"/><img src="./brand/readme/nav-license.svg" alt="License"/></picture></a>
</p>

<p align="center">
  <a href="xxhash.go"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-sum-ssum-entry-points.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-sum-ssum-entry-points-light.svg"/><img src="./brand/readme/card-sum-ssum-entry-points.svg" width="48.8%" alt="Sum &amp; SSum Entry Points"/></picture></a>&nbsp;
  <a href="go.mod"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-zero-dependency-surface.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-zero-dependency-surface-light.svg"/><img src="./brand/readme/card-zero-dependency-surface.svg" width="48.8%" alt="Zero Dependency Surface"/></picture></a>
</p>

---
<!-- markframe:end -->

The ```xxhash``` package implements the 64-bit variant of xxHash (XXH64) as described at http://cyan4973.github.io/xxHash/ without any Go standard library package dependancy nor any hash.Hash interface components.

<!-- markframe:block:xxhash-pipeline:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/diagram-xxhash-pipeline.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/diagram-xxhash-pipeline-light.svg"/><img src="./brand/readme/diagram-xxhash-pipeline.svg" width="100%" alt="XXH64 DIGEST PIPELINE (XXHASH.GO) -- INPUT → 32B STRIPES → TAIL → AVALANCHE"/></picture>
</p>
<!-- markframe:block:xxhash-pipeline:end -->

<!-- markframe:block:sec-api:start -->
<a id="api"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-api.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-api-light.svg"/><img src="./brand/readme/section-sec-api.svg" width="100%" alt="01 -- API"/></picture>
</p>
<!-- markframe:block:sec-api:end -->

```golang
// signatures
Sum(b []byte) uint64
SSum(s string) uint64
```

The minimalist approach is clean and consise and simple to use with no additional code overhead.

---

<div align="center">

<sub>Visual modules rendered with [markframe](https://github.com/grassclaw/markframe)</sub>

</div>
