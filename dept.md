# dept: 293

依存ライブラリが最新版からどれだけ遅れているか。最新版までに出たリリースを major / minor / patch に分けて数え、重みを掛けて足したもの([スコアの定義](https://github.com/shiroinock/dept#スコアの定義))。

- 合計 **293** = major 3 × 30 + minor 30 × 3 + patch 113 × 1
- 3 / 4 パッケージが遅れている、0.2 libyears
- ロックファイル:`./pnpm-lock.yaml`

| SCORE | PACKAGE | CURRENT | LATEST | MAJ | MIN | PAT | LIBYEAR | KIND |
| ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| 288 | `@types/node` | 22.20.5 | 26.6.11 | 3 | 29 | 111 | 0.2 | dev |
| 4 | `vite` | 8.3.8 | 8.4.1 | 0 | 1 | 1 | 0.1 | dev |
| 1 | `vitest` | 5.1.1 | 5.1.2 | 0 | 0 | 1 | 0.0 | dev |

<details>
<summary>最新の依存(1 件)</summary>

| PACKAGE | VERSION | KIND |
| --- | --- | --- |
| `typescript` | 7.0.2 | dev |

</details>

---

[dept](https://github.com/shiroinock/dept) で作成
