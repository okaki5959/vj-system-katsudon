# VJ System [Katsudon]

Beat-Reactive VJ System の **持込動画メイン版**。
ユーザーが投入した動画/画像をメインビジュアルとして、ビート連動で次々と切り替える。BGMはMP3プレイリスト or ライブマイク入力に対応。

プリセット素材なし・assets submoduleなしの完全自己完結型。

シンプル版（Noriben）→ [okaki5959/vj-system](https://github.com/okaki5959/vj-system)
全部のせ版（Makunouchi）→ [okaki5959/vj-system-makunouchi](https://github.com/okaki5959/vj-system-makunouchi)

## 特徴

- **動画プレイリスト** — 複数のvideoファイルをドラッグ&ドロップで投入、ビート連動でハードカット/フェード/ズーム/グリッチ切替
- **画像も混在OK** — 静止画はビートまで止まる
- **MP3プレイリスト** — Makunouchi同等の音楽プレイリスト機能、Live Micモードもあり
- **トランジション5種** — Cut / Fade / Zoom / Glitch / Random（ビートごとに変化）

## ファイル構成

- `index.html` — `VJ_System_Katsudon.html` へのリダイレクト
- `VJ_System_Katsudon.html` — 本体（単一HTML、外部依存なし）

## 公開先

- 公式サイト：[hittyaka-maker.com/atelier.html](https://hittyaka-maker.com/atelier.html)
- Vercel：[https://vj-system-katsudon.vercel.app/](https://vj-system-katsudon.vercel.app/)

## 弁当3部作

| 名前 | 役割 | 状態 |
|---|---|---|
| Noriben（のり弁） | シンプル版 | 公開中 |
| Makunouchi（幕の内） | ゴージャス全部のせ | 公開中 |
| Katsudon（かつ丼） | ユーザー持込動画がメインビジュアル | 本リポジトリ |
