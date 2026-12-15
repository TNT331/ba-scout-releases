<p align="center"><a href="README.md">English</a> &nbsp;|&nbsp; <b>日本語</b></p>

<p align="center"><img src="assets/banner-ja.png" alt="BA Scout: Broken Arrow 用のスカウト＆リプレイ オーバーレイ" width="100%"></p>

<p align="center">
  <a href="https://github.com/TNT331/ba-scout-releases/releases/latest"><img src="https://img.shields.io/github/v/release/TNT331/ba-scout-releases?label=latest&color=4f9cf0" alt="最新バージョン"></a>
  <a href="https://github.com/TNT331/ba-scout-releases/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fba-scout-global.bascout.workers.dev%2Fv1%2Fbadge%2Fdownloads&logo=github" alt="ダウンロード数"></a>
  <img src="https://img.shields.io/badge/Windows-portable-1e2229" alt="Windows、ポータブル">
  <img src="https://img.shields.io/badge/English%20%7C%20%E6%97%A5%E6%9C%AC%E8%AA%9E-1e2229" alt="英語と日本語">
</p>

<p align="center"><b><a href="https://github.com/TNT331/ba-scout-releases/releases/latest">⬇ 最新バージョンをダウンロード</a></b></p>

# <img src="assets/logo.png" width="34" align="top" alt=""> BA Scout

Broken Arrow 用のスカウト＆リプレイ オーバーレイ。

## 3.33 の新機能：リプレイ オーバーレイ

ダウンロードしたリプレイをゲームで見ている間、BA Scout が StarCraft 2 風の観戦 UI を上に表示します。画面を読んでリプレイの時計に追従し、一時停止・速度（x0.25〜x4）・スキップを自動で反映します。

**上部バー：** スコア、リプレイ時間、フェーズと残り時間、ゾーンと撃破のバー、2本の対抗バー（左：マップ上のユニット数、右：その価値、アルファ 対 ブラボー）。早く終わった試合では降伏したチームを表示。

<img src="assets/replay-bar.jpg" alt="リプレイの上部バー" width="100%">

<table>
<tr>
<td width="55%" valign="top"><b>キルフィード：</b>誰が何を撃破したかをゲームのユニットアイコン（装備違いも含む）で表示。新しいものが上、最大15件。<br><br><img src="assets/replay-killfeed.jpg" alt="リプレイのキルフィード" width="100%"></td>
<td width="45%" valign="top"><b>概要（キー 2）：</b>全プレイヤーのユニット数・価値・撃破/損失を比較用のバー付きで表示。<br><br><img src="assets/replay-overview.jpg" alt="リプレイの概要パネル" width="100%"></td>
</tr>
</table>

**数字キーで切り替える左パネル：** 2 概要、3 マップ上のユニット、4 損失ユニット、5 撃破。ゲームのアイコンと数で多い順に表示。1 で隠す。

<img src="assets/replay-units.jpg" alt="マップ上のユニット パネル" width="100%">

<table>
<tr>
<td width="50%" valign="top"><b>損失ユニット（キー 4）</b><br><br><img src="assets/replay-lost.jpg" alt="損失ユニット パネル" width="100%"></td>
<td width="50%" valign="top"><b>撃破（キー 5）</b><br><br><img src="assets/replay-kills.jpg" alt="撃破パネル" width="100%"></td>
</tr>
</table>

3.33 のその他の新機能：
- 試合ページにプレイヤーごとの内訳：種類別ユニット、カテゴリ、補給の割合
- 試合後、ライブページに「試合の詳細」ボタン
- すべての試合にコピーボタン付きのリプレイID（ゲーム内の試合履歴で探せます）
- プレイヤーの色は標準で青と赤（選べばゲームの色）
- オーバーレイはゲームのある画面に表示され、ゲームが前面のときだけ表示

## できること

### 主な機能
- **ライブ試合のスカウト** – 試合を自動で検出し、ロビーの全プレイヤー（味方も敵も）の ELO、スキル、K/D、勝率、最近の調子を表示。
- **ゲーム内オーバーレイ** – 同じスカウト情報をゲームの上に表示。ホットキーで表示/非表示。
- **プレイヤー検索** – 誰でも検索して、成績、最近の試合、デッキ、よく使うユニットを確認。
- **試合レビュー** – 最近の試合を開くと、勝者、その試合での各プレイヤーのスコア、MVP と SVP、デッキ、試合前後の ELO を表示。
- **チーター追跡** – BA Scout 利用者全員で共有するチーターリスト。疑わしいプレイヤーは試合中に表示。アプリから報告できます。
- **自分のマーク** – プレイヤーにチーターや要注意の印とメモを付けると、次に会ったときに表示。
- **お気に入り** – プレイヤーを固定してすぐ確認。
- **メインとサブアカウント** – 別の Steam アカウントでプレイすると気付き、メインかサブかを確認。サイドバーからアカウントを切り替え。
- **リプレイ オーバーレイ** – リプレイ上に StarCraft 2 風の観戦 UI：対抗バー付きの上部バー、実際のユニットアイコンのキルフィード、数字キーで切り替えるプレイヤーパネル。
- **自動更新** – 新しいバージョンが左下に表示され、ワンクリックで更新。

### その他
- 直近10試合を色付きの四角で表示し、勝敗がひと目でわかる
- 試合後、終わったばかりの試合での全プレイヤーのスコア
- 各プレイヤーのデッキをゲームの専門化バッジと国旗で表示
- 敵（と味方）のデッキと陣営のチーム内訳
- よくプレイするマップと、マップごとの成績
- 「以前一緒にプレイ」– 過去の試合で会ったプレイヤー
- 自分もプレイした試合に「You」タグ
- 過去の試合の ELO の横に現在の ELO
- 変更できるプレイヤーの色
- オーバーレイと主なタブのホットキー
- Broken Arrow と一緒に BA Scout を起動するオプション
- 英語と日本語
- 問題が起きたときに送れる診断ファイル
- ポータブル：インストーラ不要、フォルダの外には何も書き込みません

## スクリーンショット

**試合レビュー：** 勝者、MVP と SVP、デッキ、各プレイヤーのスコア

<img src="assets/game.jpg" alt="試合レビュー ページ" width="100%">

**プレイヤープロフィール：** 成績、最近の試合、マップ、使用ユニット

<img src="assets/player.jpg" alt="プレイヤープロフィール" width="100%">

**ELO の推移とよく使うユニット**

<img src="assets/elo.jpg" alt="直近20試合の ELO とよく使うユニット" width="100%">

BA Scout が読むのはゲームのログファイルと公開されている試合データだけです。ゲームのメモリや通信には一切触れません。

## インストール
1. **Releases**（右側）を開き、最新リリースから `BA-Scout-Portable-<version>.zip` をダウンロード。
2. 書き込みできる場所に展開（Program Files の中は不可）。
3. `BA Scout.cmd`（または `BA Scout\BA Scout.exe`）を起動。

## 更新
3.30.0 以降、新しいバージョンが左下に表示され（黄 = マイナー、赤 = メジャー）、クリックで自動更新します。

## 予定している機能

### より詳しい試合履歴
- タイムラインスライダー：試合の任意の時点で、各プレイヤーの投入・生存・損失ユニットを確認
- フェーズごとのユニット使用：試合を15分ずつ3つのフェーズに分けて表示（短い試合は到達したフェーズまで）
- 詳しいプレイヤーとチームの分析：ユニットごとのダメージ、生存時間、カテゴリ別の使用、チームやロビーとの比較

### 観戦（ライブ試合を見るとき）
- 自分がどちらのチームにもいなくても両チームをスカウトし、自分の試合として数えない
- 試合後にリプレイへ案内

オープンソース（GPL-3.0）：コードは https://github.com/TNT331/ba-scout
