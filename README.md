## 掲示板アプリ

### 写真が投稿できる掲示板アプリです

#### リポジトリをクローンする

```
git clone git@github.com:kokomoY/2026suiyou12gen.git
```

#### 起動

```
cd dockertest
```

```
docker compose up
```

#### MySQL 
```
docker compose exec mysql example_db
```
##### TABLE 追加
```
CREATE TABLE `bbs_entries` (
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `body` TEXT NOT NULL,
    `created_at` DATETIME DEFAULT CURRENT_TIMESTAMP`
);
```
##### 画像を保存するパスを入れておくカラム
```
ALTER TABLE `bbs_entries` ADD COLUMN image_filename TEXT DEFAULT NULL;
```

#### アクセス

```
http://[EC2インスタンスのアドレス]/bbsimagetest.php
```
