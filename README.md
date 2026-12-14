# ドクターフィッシュ くすぐり我慢

スマホのブラウザで遊べる縦画面のハイパーカジュアルゲーム。
足を押さえるとドクターフィッシュが集まって垢を食べ、離すと散る。
くすぐったいメーターが振り切れる前に止める「欲張りと我慢」のゲーム。

**遊ぶ:** https://ktro5296.github.io/doctor-fish/

- HTML / CSS / JavaScript (Canvas) のみ。ビルド不要
- 効果音は Web Audio API で生成
- バランス調整は `index.html` 冒頭の `CONFIG`、足の種類は `FOOT_TYPES`
- `ogp.png` / `favicon.png` は `tools/ogp.html` を Chrome の headless スクリーンショットで書き出したもの
