# ARサイズ確認デモ

Vircre営業デモ用のAR Quick Lookページです。  
QRコードをiPhoneで読み込むと、会議室内に3Dモデルを実寸で表示できます。

## 公開URL

GitHub Pagesで公開後、以下のURLでアクセスできます。

```
https://<GitHubユーザー名>.github.io/<リポジトリ名>/
```

## ファイル構成

```
vircre-ar-demo/
  index.html        # ARデモページ本体
  .htaccess         # Apache用MIMEタイプ設定（GitHub Pagesでは不要だが残置）
  assets/
    model.usdz      # 表示する3Dモデル（Git LFS推奨）
```

## 動作環境

| 環境 | 動作 |
|------|------|
| iPhone Safari | AR Quick Lookで3Dモデルを表示 |
| PC / Android | 非対応の案内を表示 |

## 注意事項

- AR Quick Lookは**iPhoneのSafari専用**です
- ローカル環境（`file://`）では動作しません。必ずHTTPS経由でアクセスしてください
- `model.usdz` が5MB以上の場合、[Git LFS](https://git-lfs.github.com/) の利用を推奨します
