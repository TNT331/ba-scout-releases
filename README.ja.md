<p align="center"><a href="README.md">English</a> &nbsp;|&nbsp; <b>日本語</b></p>

<p align="center"><img src="assets/banner-snow-ja.png" alt="BA Scout: Broken Arrow 用のスカウト、リプレイ オーバーレイと 3D リプレイマップ" width="100%"></p>

<p align="center">
  <a href="https://github.com/TNT331/ba-scout-releases/releases/latest"><img src="https://img.shields.io/github/v/release/TNT331/ba-scout-releases?label=latest&color=4f9cf0" alt="最新バージョン"></a>
  <a href="https://github.com/TNT331/ba-scout-releases/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fba-scout-global.bascout.workers.dev%2Fv1%2Fbadge%2Fdownloads&logo=github" alt="ダウンロード数"></a>
  <img src="https://img.shields.io/badge/Windows-portable-1e2229" alt="Windows、ポータブル">
  <img src="https://img.shields.io/badge/English%20%7C%20%E6%97%A5%E6%9C%AC%E8%AA%9E-1e2229" alt="英語と日本語">
</p>

<p align="center"><b><a href="https://github.com/TNT331/ba-scout-releases/releases/latest">⬇ 最新バージョンをダウンロード</a></b></p>

# <img src="assets/logo.png" width="34" align="top" alt=""> BA Scout

Broken Arrow 用のスカウト、リプレイ オーバーレイと 3D リプレイマップ。

> ❄ **雪のシーズン：** 2月末までアプリは雪の見た目：メニューに降る雪、パネルの霜、上部のつらら。左下の「雪のテーマ」スイッチでオフにできます。

<p align="center"><img src="assets/snow.svg" alt="" width="100%"></p>

## ❄ 3.33.8 の新機能

不具合の修正:
- **BATRACE が遅いときの検索を高速化：** 止まったリクエストで 1 分待つことがなくなりました。8 秒応答がなければもう一方のチャンネルにも問い合わせます。
- **接続ランプ：** BATRACE の応答が遅いときは赤の「接続なし」ではなく黄色の「BATRACE 応答遅延」。
- **Esc と戻る：** リプレイで Esc を押すと戻り、「戻る」で前のスクロール位置に戻ります。
- **リプレイ：** プレイヤー名をクリックでプロフィールを開く。
- **マップ：** すべてのマップで水・森・道路が正しく表示されます（3.33.7 で修正）。
- **雪のテーマ**がクリスマスの見た目に代わりました。

すべての変更は[リリースノート](https://github.com/TNT331/ba-scout-releases/releases)にあります。

<p align="center"><img src="assets/snow.svg" alt="" width="100%"></p>

## 機能

### ライブ試合のスカウトとオーバーレイ
試合を自動で検出し、ロビーの全プレイヤー（味方も敵も）を表示：ELO、スキル、K/D、勝率、直近10試合、デッキ、チーター警告、勝敗で増減する ELO。同じ情報をゲームの上にも表示し、ホットキーで表示 / 非表示。

<img src="assets/live.jpg" alt="ライブ試合ページ" width="100%">

### プレイヤープロフィール
名前または ID で検索：ELO に対するスキル、ELO の推移、勝率、K/D、試合ごとの結果、よく遊ぶマップ、持ってきそうなデッキと使うユニット、航空機やヘリの開幕などの警告。

<img src="assets/app-player.jpg" alt="プレイヤープロフィール" width="100%">

### リプレイマップ
ダウンロードしたリプレイに戦場のマップ（アイデアは JohnJinHM さんの BA-Briefing より）。競技マップの実際の地形、建物、森林、占領ゾーンの上を全ユニットが動きます。

<img src="assets/app-map-3d.jpg" alt="3D リプレイマップ" width="100%">

- **ユニットの種類ごとの 3D モデル**（青と赤で約85種）。砲塔が狙い、損傷すると煙と炎、被弾の閃光、残骸、高度を飛ぶ航空機、ヘリらしく飛ぶヘリ。
- **何がどこで起きたか：** 射撃、ミサイル、砲撃、煙幕、補給範囲、占拠された建物、出撃地点、ユニットアイコンとポイント付きのキルフィード。
- **再生コントロール：** 再生 / 一時停止、10秒戻る・進む、速度 1×〜16×、マップ・統計・グラフ共通の時間スライダー。W A S D で移動、マウス中ボタンで回転。

<table>
<tr>
<td width="50%" valign="top"><b>2D はユニットの種類ごとのシンプルな記号</b><br><br><img src="assets/app-map-2d.jpg" alt="2D リプレイマップ" width="100%"></td>
<td width="50%" valign="top"><b>統計を横に並べた全画面</b><br><br><img src="assets/app-map-full.jpg" alt="統計パネル付きの全画面リプレイマップ" width="100%"></td>
</tr>
</table>

**リプレイページ：** スコア、フェーズとゾーン、軍の価値などのグラフ（チーム別・プレイヤー別）、任意の時点での各プレイヤーのユニット・損失・撃破。マップは小さいウィンドウ、半画面、全画面。

<img src="assets/app-replay-page.jpg" alt="グラフと小さなマップのリプレイページ" width="100%">

<table>
<tr>
<td width="50%" valign="top"><b>ユニットモデル</b><br><br><img src="assets/models.jpg" alt="3D ユニットモデルの一部" width="100%"></td>
<td width="50%" valign="top"><b>ゲーム自身のファイルから作ったマップ</b><br><br><img src="assets/new-maps.jpg" alt="Coal Mountain、Daugavpils、Kadaga Military Base、Nuclear Lenin、Tallinn Fortress" width="100%"></td>
</tr>
</table>

### ゲーム内のリプレイ オーバーレイ
ゲームでリプレイを見ている間、StarCraft 2 風の観戦 UI を上に表示。画面からリプレイの時計を読むので、一時停止・速度・スキップも自動で追従します。

<img src="assets/replay-bar.jpg" alt="リプレイのトップバー" width="100%">

<table>
<tr>
<td width="55%" valign="top"><b>キルフィード</b>（ゲーム自身のユニットアイコン）<br><br><img src="assets/replay-killfeed.jpg" alt="リプレイのキルフィード" width="100%"></td>
<td width="45%" valign="top"><b>数字キーでプレイヤーパネル：</b>概要、マップ上のユニット、失ったユニット、撃破<br><br><img src="assets/replay-overview.jpg" alt="リプレイの概要パネル" width="100%"></td>
</tr>
</table>

### 試合レビュー
最近の試合を開くと：勝者、MVP と SVP、デッキ、その試合での各プレイヤーのスコア、前後の ELO。

<img src="assets/game.jpg" alt="試合レビュー ページ" width="100%">

### チーター追跡
- **グローバル チーターリスト**を BA Scout の全ユーザーで共有。疑い・登録済みのプレイヤーはロビーで警告。アプリから報告でき、管理者は直接登録できます。
- **自分のマーク：** チーターまたは疑わしいとしてメモ付きでマーク。名前を変えて再び現れても警告します。

<img src="assets/app-admin-mark.jpg" alt="プレイヤーページ：自分のマーク、グローバルリスト、チーターとして登録ボタン" width="100%">

### マイデッキ
この PC の各 Steam アカウントの全デッキとユニット。「転送」で別のアカウントにコピー（元のデッキは変わりません）。「削除」は確認のあと、サインイン中のアカウントからデッキを外します（BA Scout がコピーを保存）。

<img src="assets/app-decks.jpg" alt="マイデッキ ページ" width="100%">

### 設定
オーバーレイの位置・サイズ・列・自動で隠す、プレイヤーの色（ゲームの色も可）、ホットキー、Broken Arrow と一緒に起動、英語 / 日本語。

<img src="assets/app-settings.jpg" alt="設定ページ" width="100%">

### その他
- お気に入り：プレイヤーをピン留め
- メイン / サブアカウント：別の Steam アカウントを検出し、切り替え可能
- 直近10試合を色付きの四角で表示
- 各プレイヤーのデッキを専門化バッジと国旗で表示
- 敵（と味方）のデッキと陣営のチーム別内訳
- 「前に一緒に遊んだ」、自分も参加した試合に「You」タグ
- 現在の ELO と過去の試合時の ELO を並べて表示
- 自動更新：新しいバージョンが左下に表示され、ワンクリックでインストール
- 問題があったときに送れる診断ファイル
- ポータブル：インストーラ不要、フォルダの外には何も書き込みません
- 12月と1月初めは冬の見た目（オフにできます）

ライブ試合と試合レビューのスクリーンショットのプレイヤーは架空です。

BA Scout が読むのはゲームのログファイルと公開されている試合データだけです。ゲームのメモリや通信には一切触れません。

## インストール
1. **Releases**（右側）を開き、最新リリースから `BA-Scout-Portable-<version>.zip` をダウンロード。
2. 書き込みできる場所に展開（Program Files の中は不可）。
3. `BA Scout.cmd`（または `BA Scout\BA Scout.exe`）を起動。

## 更新
3.30.0 以降、新しいバージョンが左下に表示され（黄 = マイナー、赤 = メジャー）、クリックで自動更新します。

## 予定している機能

### より詳しい試合履歴
- フェーズごとのユニット使用：試合を15分ずつ3つのフェーズに分けて表示（短い試合は到達したフェーズまで）
- 詳しいプレイヤーとチームの分析：ユニットごとのダメージ、生存時間、カテゴリ別の使用、チームやロビーとの比較

### 観戦（ライブ試合を見るとき）
- 自分がどちらのチームにもいなくても両チームをスカウトし、自分の試合として数えない
- 試合後にリプレイへ案内

<p align="center"><img src="assets/snow.svg" alt="" width="100%"></p>

オープンソース（GPL-3.0）：コードは https://github.com/TNT331/ba-scout
