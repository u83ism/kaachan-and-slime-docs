# slime-architecture-rules

Slime Architectureの理論（`docs/ja/`）と、共通定義パッケージ `@u83ism/architecture-rules`（`src/`）の正本。全体像は `README.md` を参照。

## 隣のKaachanへの影響

- 隣のKaachan（`../kaachan`）は、このパッケージを `file:` で参照している。`src/rules-catalog.ts` を変えて `npm run build` すると、Kaachanはすぐに新しいカタログを使う
- カタログにルールを足したら、Kaachanで `npm test` を流して影響を確かめる。Kaachanの `tests/unit/registry.test.ts` は、まだ実装していないルールのIDが `NOT_YET_IMPLEMENTED` に無いと落ちる。そのIDの追加と実装は、Kaachan側の作業として引き継ぐ（2026-12-17、ドメインの軸のルール4つを足して、Kaachanのテストが1件落ちた）
