# dept: 303

依存ライブラリが最新版からどれだけ遅れているか。最新版までに出たリリースを major / minor / patch に分けて数え、重みを掛けて足したもの([スコアの定義](https://github.com/shiroinock/dept#スコアの定義))。

- 合計 **303** = major 3 × 30 + minor 31 × 3 + patch 120 × 1
- 4 / 4 パッケージが遅れている、0.7 libyears
- ロックファイル:`./pnpm-lock.yaml`

| SCORE | PACKAGE | CURRENT | LATEST | MAJ | MIN | PAT | LIBYEAR | KIND |
| ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| 292 | `@types/node` | 22.20.5 | 26.6.12 | 3 | 29 | 115 | 0.2 | dev |
| 7 | `vite` | 8.3.8 | 8.4.4 | 0 | 1 | 4 | 0.1 | dev |
| 3 | `typescript` | 7.0.2 | 7.1.2 | 0 | 1 | 0 | 0.4 | dev |
| 1 | `vitest` | 5.1.1 | 5.1.2 | 0 | 0 | 1 | 0.0 | dev |

---

[dept](https://github.com/shiroinock/dept) で作成
