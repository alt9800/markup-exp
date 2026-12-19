磯鳥堰 太田川水門 3Dモデル デモ用ファイル

images/poster/     宣材カット15枚（長辺1000px。07〜13は背景透明）
images/renders/    確認用レンダ9枚
images/print_kit/  3Dプリント用キットの画像3枚
images/mock/       水門モック（手回し・3Dプリント）のカット9枚（長辺1400px、背景透明）
output/            GLB（水門単体・ジオラマ）、3D Tiles の tileset、ゲート開閉の定義
viewer.html        Cesium で航空写真に重ねて見るビューア

ビューアの開き方（ネット接続が必要）:
  このフォルダで  python3 -m http.server 8000  を実行し、
  ブラウザで  http://localhost:8000/viewer.html  を開く。
  viewer.html を直接ダブルクリックしても動きません。

GLB だけ見るなら、output/*.glb を https://gltf-viewer.donmccurdy.com などに
ドラッグすれば、スマホでも見られます（開閉アニメーション入り）。
