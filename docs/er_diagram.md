# キヅキ ER図

```mermaid
erDiagram
    users ||--o{ condition_records : "記録する"
    conditions ||--o{ condition_records : "選ばれる"

    users {
        bigint id PK
        string email UK "NOT NULL メールアドレス"
        string crypted_password "暗号化したパスワード"
        string salt "暗号化に使う値"
        string remember_me_token "ログイン状態の保持"
        datetime remember_me_token_expires_at "保持の期限"
        string reset_password_token "本リリース パスワード再設定"
        datetime reset_password_token_expires_at "本リリース 再設定の期限"
        datetime reset_password_email_sent_at "本リリース メール送信日時"
        integer access_count_to_reset_password_page "本リリース 再設定画面の表示回数"
        datetime created_at "NOT NULL"
        datetime updated_at "NOT NULL"
    }

    conditions {
        bigint id PK
        string name UK "NOT NULL 状態の言葉"
        text hint "NOT NULL パートナー向けヒント"
        integer list_number "NOT NULL 表示順"
        datetime created_at "NOT NULL"
        datetime updated_at "NOT NULL"
    }

    condition_records {
        bigint id PK
        bigint user_id FK "NOT NULL 記録した人"
        bigint condition_id FK "NOT NULL 選んだ状態"
        string share_key UK "NOT NULL 共有URL用の合いかぎ"
        datetime share_end_at "NULL可 リンクの期限"
        datetime created_at "NOT NULL 記録した日時"
        datetime updated_at "NOT NULL"
    }
```

## テーブル

| テーブル | 役割 |
| :---- | :---- |
| users | 伝える側のアカウント。受け取る側はログインしないため、登録しない |
| conditions | 状態の選択肢と、その状態に対応する定型のヒント |
| condition_records | 「いつ、誰が、どの状態を選んだか」の記録。1件につき共有URLを1つ持つ |

## リレーション

- users と condition_records は 1対多（1人が、何回も記録する）
- conditions と condition_records は 1対多（1つの状態が、何回も選ばれる）

## 設計の方針

- 共有URLは記録ごとに発行する。`share_key` は Rails の `has_secure_token :share_key` で作る
- `share_end_at` が空なら期限なし。期限切れやリンクの無効化を追加するときは、この列に日時を入れる
- 受け取る画面の「〇月〇日 〇時時点の状態」は、`created_at` を表示する
- LINE共有はURLを組み立てるだけ、利用規約などは固定のページのため、テーブルは持たない
