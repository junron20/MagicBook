# MagicBook
DRMなしEPUB 2/3の基本的なリフロー本文向けの静的PWA。書籍は端末のIndexedDBに保存し、サーバーに送信しません。原本は別途保管してください。

## 公開
Settings → Pages → Deploy from a branch → main / (root) → Save。公開URLをSafariで開いてホーム画面に追加します。

## 制約
DecompressionStream('deflate-raw') 対応ブラウザが必要。DRM、ZIP64、固定レイアウト、縦書き、出版社CSS、SVG本文、厳密なページ送り、バックアップは未対応。実機テスト未実施。