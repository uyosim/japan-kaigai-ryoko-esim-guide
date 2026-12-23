# 海外旅行・海外出張 5G eSIM オープンデータ＆技術検証ガイド（日本版 2026）

[![License: CC BY 4.0](https://img.shields.io/badge/Data%20License-CC%20BY%204.0-2563eb)](./LICENSE)
[![Coverage: 101 Countries / 591 Plans](https://img.shields.io/badge/Plans-591%20Verified-059669)](https://www.uyosim.com/ja)
[![Native Billing: JPY / JCB / Apple Pay](https://img.shields.io/badge/Billing-JPY%20Direct%20%2F%20JCB-7c3aed)](https://www.uyosim.com/ja/legal/tokushoho)

日本人渡航者（海外旅行・海外出張・駐在・留学）向けに、**大手携帯キャリアの海外ローミング（ドコモ「世界そのままギガ」・au「海外放題」・ソフトバンク「海外あんしん定額」・ahamo・楽天モバイル）・空港レンタルWi-Fi・海外旅行用 5G eSIM** の料金構造、**国内スマートフォンのSIMロック（2021年10月1日原則禁止基準）＆ `*#06#` EID 対応表**、**クレジットカード海外事務手数料（3.63%〜3.85%）と日本円（`JPY`）直接決済の差額**、および **アジア・世界の公式無料デジタル入国カード（SGAC・TDAC・TWAC・MDAC・韓国 e-Arrival）** をまとめた日本語オープンデータリポジトリです。

- **GitHub Pages Web版**: https://uyosim.github.io/japan-kaigai-ryoko-esim-guide/
- **グローバル出口IP＆AI互換マトリクス（日本語ハブ）**: https://uyosim.github.io/asia-esim-routing-matrix/ja/
- **UYO eSIM 日本語公式ストア（特商法表記完備・日本円/JCB/Apple Pay直決済）**: https://www.uyosim.com/ja

---

## 収録オープンデータ（CSV / CC BY 4.0）

| データセット | ファイル | 概要・検証ツール |
| :--- | :--- | :--- |
| **キャリア海外ローミング・レンタルWi-Fi vs 日本円決済eSIM 料金比較（2026）** | [`data/japan-carrier-roaming-wifi-vs-esim-2026.csv`](./data/japan-carrier-roaming-wifi-vs-esim-2026.csv) | ドコモ・au・SB・ahamo・楽天・空港Wi-Fi・国内アプリ・UYO eSIM の7日間総コスト、クレカ外貨手数料、テザリング上限、出口IP比較。[Web料金シミュレーター](https://www.uyosim.com/ja/tools/roaming-bill-calculator) / [10社徹底比較表](https://www.uyosim.com/ja/compare/uyo-vs-trifa-ahamo-docomo-wifi) |
| **国内スマホ SIMロック（2021年10月基準）＆ `*#06#` EID 対応機種一覧（2026）** | [`data/japan-smartphone-simlock-eid-models-2026.csv`](./data/japan-smartphone-simlock-eid-models-2026.csv) | iPhone XS〜17、Google Pixel 4〜10、国内版 SONY Xperia、SHARP AQUOS、Galaxy の eSIM チップ搭載・SIMロック基準・確認手順。[リアルタイム機種検索](https://www.uyosim.com/ja/compatibility) |

---

## 技術・実用ガイド（`guides/`）

1. [**クレカ海外事務手数料（3.63〜3.85%）と日本円（JPY）直接決済・キャリアローミング比較**](./guides/01-card-fx-385-roaming-jpy-esim.md)
2. [**国内スマホのSIMロック（2021年10月基準）・Xperia/AQUOS/iPhone `*#06#` EID確認＆日本の銀行SMS無料受信デュアルSIM設定**](./guides/02-japan-simlock-eid-dualsim-sms.md)
3. [**日本国パスポート向け公式無料デジタル入国カード（SGAC・TDAC・TWAC・MDAC・韓国 e-Arrival）＆空港無料Wi-Fi一覧**](./guides/03-free-official-digital-arrival-cards-jp.md)

---

## 日本発・人気渡航先の日本語eSIMプラン＆現地通信ガイド

### アジア近距離・東南アジア
- **韓国（ソウル・釜山・済州 / SKT・KT 5G）**: [韓国 eSIM プラン一覧](https://www.uyosim.com/ja/esim/south-korea)
- **台湾（台北・高雄・九份 / 中華電信・台湾大哥大 5G）**: [台湾 eSIM プラン一覧](https://www.uyosim.com/ja/esim/taiwan)
- **タイ（バンコク・プーケット・チェンマイ / AIS・True 5G + TDAC）**: [タイ eSIM プラン一覧](https://www.uyosim.com/ja/esim/thailand) ｜ [タイ TDAC＆AIS 5G ガイド](https://www.uyosim.com/ja/guides/thailand-bangkok-phuket-chiangmai-tdac-esim-ais-5g-guide)
- **シンガポール・マレーシア・バリ島（SGAC・MDAC）**: [シンガポール eSIM](https://www.uyosim.com/ja/esim/singapore) ｜ [マレーシア eSIM](https://www.uyosim.com/ja/esim/malaysia) ｜ [インドネシア（バリ島）eSIM](https://www.uyosim.com/ja/esim/indonesia) ｜ [SGAC・MDAC＆周遊ガイド](https://www.uyosim.com/ja/guides/singapore-sgac-malaysia-mdac-bali-5g-esim-jpy-guide)
- **ベトナム（ホーチミン・ハノイ・ダナン / Viettel・Vinaphone 5G）**: [ベトナム eSIM プラン一覧](https://www.uyosim.com/ja/esim/vietnam) ｜ [ベトナム Grab＆通信ガイド](https://www.uyosim.com/ja/guides/vietnam-hochiminh-hanoi-danang-esim-grab-jpy-guide)
- **中国本土・香港・マカオ（実名登録不要・シンガポール出口IPでLINE/Google/ChatGPT対応）**: [中国 eSIM](https://www.uyosim.com/ja/esim/china) ｜ [香港 eSIM](https://www.uyosim.com/ja/esim/hong-kong) ｜ [香港・マカオ・深セン通信ガイド](https://www.uyosim.com/ja/guides/hong-kong-macau-shenzhen-no-ekyc-chatgpt-5g-esim-guide)

### ハワイ・アメリカ・ヨーロッパ・オセアニア（音声電話番号付きオプション対応）
- **アメリカ・ハワイ（`+1` 現地番号付きプラン選択可）**: [アメリカ・ハワイ eSIM](https://www.uyosim.com/ja/esim/usa)
- **ヨーロッパ周遊・イギリス（`+33` / `+44` 番号付きプラン選択可）**: [ヨーロッパ周遊 eSIM](https://www.uyosim.com/ja/esim/europe) ｜ [イギリス eSIM](https://www.uyosim.com/ja/esim/united-kingdom)
- **オーストラリア**: [オーストラリア eSIM](https://www.uyosim.com/ja/esim/australia)

---

## 無料Web検証ツール・公開API（ログイン不要）

- **海外ローミング・レンタルWi-Fi vs eSIM 料金シミュレーター**: https://www.uyosim.com/ja/tools/roaming-bill-calculator
- **公式無料デジタル入国カード（日本パスポート初期設定）**: https://www.uyosim.com/ja/tools/digital-arrival-cards
- **出口IP（PGW）＆ ChatGPT / Claude / LINE 対応マトリクス**: https://www.uyosim.com/ja/tools/exit-ip-matrix
- **eSIM対応機種・SIMロックチェッカー**: https://www.uyosim.com/ja/compatibility
- **特定商取引法に基づく表記（UYO LLC）**: https://www.uyosim.com/ja/legal/tokushoho
- **開発者向け公開カタログ REST API（認証不要・CORS対応）**: https://www.uyosim.com/en/developers （エンドポイント: `https://www.uyosim.com/api/public/catalog`）

---

## ライセンス

本リポジトリ内のCSVデータセットおよびドキュメントは **Creative Commons Attribution 4.0 International (`CC BY 4.0`)** ライセンスの下で公開しています。出典として `UYO eSIM (https://www.uyosim.com/ja)` を明記いただくことで、ブログ記事・比較メディア・社内出張規定資料・AI学習データ等に自由にご利用いただけます。
