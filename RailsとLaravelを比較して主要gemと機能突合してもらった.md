## 1. **認証・認可**

| パッケージ                                    | 用途                  | 補足                                   |
| ---------------------------------------- | ------------------- | ------------------------------------ |
| **Laravel Breeze / Jetstream / Fortify** | ユーザー認証（ログイン・登録・2FA） | 公式。Breezeは軽量、Jetstreamはチーム対応やAPIも含む。 |
| **spatie/laravel-permission**            | 権限・ロール管理            | Ransack的ではないけど、Punditの代わりに権限管理で必須級。  |

---

## 2. **検索・フィルタリング**

| パッケージ                            | 用途                  | 補足                       |
| -------------------------------- | ------------------- | ------------------------ |
| **spatie/laravel-query-builder** | URLクエリ → Eloquent条件 | Ransackに最も近い。            |
| **Laravel Scout**                | フルテキスト検索            | Algolia、Meilisearch連携向け。 |

---

## 3. **API開発**

| パッケージ                      | 用途            | 補足            |
| -------------------------- | ------------- | ------------- |
| **laravel/sanctum**        | SPA・モバイルAPI認証 | 軽量トークンベース。    |
| **laravel/passport**       | OAuth2        | より本格的なAPI認証。  |
| **spatie/laravel-fractal** | APIレスポンス変換    | JSON API整形向け。 |

---

## 4. **ユーティリティ系**

| パッケージ                          | 用途          | 補足                            |
| ------------------------------ | ----------- | ----------------------------- |
| **spatie/laravel-activitylog** | モデル操作の履歴・ログ | Railsの `audited` みたいな感覚。      |
| **spatie/laravel-backup**      | バックアップ管理    | DB・ファイルの自動バックアップ。             |
| **barryvdh/laravel-debugbar**  | デバッグ        | Railsの `byebug` + `bullet` 的。 |
| **barryvdh/laravel-dompdf**    | PDF生成       | BladeテンプレートからPDF生成。           |

---

## 5. **フロント系統・管理画面**

| パッケージ                           | 用途        | 補足                       |
| ------------------------------- | --------- | ------------------------ |
| **filament/filament**           | 管理画面作成    | RailsのActiveAdmin的ポジション。 |
| **laravel/nova**                | 管理画面      | 有料だけどデファクト級。             |
| **spatie/laravel-medialibrary** | 画像・ファイル管理 | モデルとメディアを簡単紐付け。          |

---

## 6. **スケジューリング・キュー**

| パッケージ                               | 用途         | 補足               |
| ----------------------------------- | ---------- | ---------------- |
| **laravel/horizon**                 | Redisキュー管理 | キューの可視化・監視。      |
| **spatie/laravel-schedule-monitor** | スケジュール監視   | Cronやスケジューラの可視化。 |

----

## 1. **認証・Devise的なもの**

* Laravel公式が **Breeze / Jetstream / Fortify** を提供。
* ほぼDevise不要。

  * Breeze → シンプル
  * Jetstream → チーム機能や2FA込み
  * Fortify → API中心に使える

---

## 2. **認可・CanCan的なもの**

* Laravel標準の **Policy / Gate** でほとんど代用可能。
* Spatieの `laravel-permission` は「複雑なロール管理や権限グラフ」が必要な場合に補助的に使うくらい。

---

## 3. **ページネーション・Kaminari的なもの**

* Laravelは **標準で `paginate()`** がある。

```php
$users = User::paginate(20);
```

* RailsのKaminariみたいに軽くカスタムしたいなら **laravel/pagination** で十分。

---

## 4. **ファイルアップロード・Shrine的なもの**

* Laravel公式は **`Storage` + `Filesystem`** でファイル管理。
* 高度なバリデーションや変換を自作したい場合は、Shrineのようなライブラリを別途導入することもあるが、デフォルトでも十分。