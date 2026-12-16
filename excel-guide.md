---
layout: page
title: AI×Excel活用 完全まとめ
permalink: /excel-guide/
description: "関数・VBAマクロ・ピボットテーブル・エラー値・表記ゆれまで。Excelの「これどう書けばいい」をAIに日本語で頼むコピペ用プロンプトを場面別にまとめました。"
---

# AI×Excel活用 完全まとめ｜関数・VBA・ピボット・エラー値まで

「この集計、関数どう組めばいいんだっけ」——Excelで手が止まる瞬間は、関数名やエラーの意味を忘れたときにやってきます。このページは、このサイトで公開しているExcel関連の記事を場面別にまとめたインデックスです。今どんな作業でつまずいているかから、必要な記事にすぐたどり着けます。

どの記事も「コピペで使えるプロンプト」と「反映前に確認すべきチェックポイント」をセットで紹介しています。AIが作った数式やマクロをそのまま貼るのではなく、最後に人の目で確認する——という考え方は全記事共通です。

## 数式・関数を組む

やりたい集計や抽出を日本語で伝えるだけで、関数を組み立ててもらう場面です。

- [Excelの関数をAIに作らせる｜「日本語で頼むだけ」入門]({{ site.baseurl }}{% post_url 2026-07-14-ai-excel-kansu %}) — 列・条件・バージョンの3つを伝えるだけで数式が返ってくる型
- [Excelピボットテーブルの作り方をAIに聞く｜クロス集計]({{ site.baseurl }}{% post_url 2026-08-08-ai-pivot-table %}) — 行・列・値のどこに何を置くか迷ったときの聞き方

## トラブル対応・データ整形

エラーや表記のばらつきなど、原因が分かりにくい作業をAIに切り分けてもらう場面です。

- [Excelのエラー値をAIに聞く｜原因究明と直し方]({{ site.baseurl }}{% post_url 2026-08-12-ai-excel-error %}) — #N/Aや#REF!など、エラーの種類ごとの聞き方のコツ
- [Excelの表記ゆれをAIで統一｜全角半角のばらつき解消]({{ site.baseurl }}{% post_url 2026-08-16-ai-excel-hyokiyure %}) — 関数を組まずに表記ゆれの候補と置換ルールを洗い出す方法
- [Excelで2つの表を突合する｜差分・重複をAIで見つける]({{ site.baseurl }}{% post_url 2026-10-12-ai-excel-totsugo %}) — 照合キーと欲しい結果を決めて、入金漏れや金額違い、重複を探す数式を作る方法
- [CSVの文字化け・先頭の0消えをAIで直す｜Excelの開き方]({{ site.baseurl }}{% post_url 2026-10-14-ai-excel-csv-mojibake %}) — CSVを開いたときの文字化けの直し方を、状況を伝えてAIに手順を作ってもらう
- [Excelの条件付き書式をAIに頼む｜期限切れの行を自動で色付け]({{ site.baseurl }}{% post_url 2026-10-15-ai-excel-jouken-tsuki-shoshiki %}) — 期限切れなど、色を付けたい条件を日本語で伝えて書式の設定手順を作ってもらう
- [Excelのドロップダウンリストの作り方｜AIに頼んで入力ミスを防ぐ]({{ site.baseurl }}{% post_url 2026-10-18-ai-excel-dropdown-list %}) — 選択肢の置き場所や連動リストを伝えて、入力ミスを防ぐ設定手順と数式を作ってもらう
- [Excelの日付・曜日・営業日計算をAIに頼む｜期限管理]({{ site.baseurl }}{% post_url 2026-11-02-ai-excel-hizuke-keisan %}) — 起点・数え方・表示の3点を伝えて、営業日や勤続年数、和暦表示の数式を作ってもらう
- [前任者のExcel関数をAIに解説させる｜読めない数式の読み方]({{ site.baseurl }}{% post_url 2026-11-10-ai-excel-kansu-kaisetsu %}) — 引き継いだ長い数式を貼って、1行ずつ日本語で解説してもらい、検算で確かめる方法
- [Excelで氏名を姓と名に分ける｜AIで関数を作る方法]({{ site.baseurl }}{% post_url 2026-11-13-ai-excel-shimei-bunkatsu %}) — 全角・半角スペースの混在を吸収して分割し、スペースのない氏名は「要確認」にして人が直す方法
- [Excelの複数シートを1つにまとめる｜AIに頼む手順]({{ site.baseurl }}{% post_url 2026-11-23-ai-excel-fukusu-sheet-matome %}) — 月別・支店別のシートを、バージョンとくり返しの有無に合う方法で1枚の一覧にまとめ、行数と合計で検算する方法
- [差し込み印刷をAIに聞く｜宛名ラベルの作り方と直し方]({{ site.baseurl }}{% post_url 2026-12-04-ai-sashikomi-insatsu %}) — Excelの住所録の見出しと刷りたいものを伝えて、Wordで宛名を刷る手順を作ってもらう方法
- [Excelの印刷がはみ出す｜AIに聞く1ページに収める方法]({{ site.baseurl }}{% post_url 2026-12-06-ai-excel-insatsu-hamidashi %}) — 表の大きさ・用紙・症状・ゴールを伝えて、横幅を1ページに収め、2枚目以降にも見出しを出す設定手順を作ってもらう方法
- [Excelの重複をAIに聞く｜名簿のダブりを安全に消す方法]({{ site.baseurl }}{% post_url 2026-12-08-ai-excel-choufuku-sakujo %}) — 「何が同じなら同じとみなすか」を先に決め、印を付けて確かめてから、名簿のダブりを消す手順を作ってもらう方法
- [Excelの空白行をAIに聞く｜一括で消す安全な手順]({{ site.baseurl }}{% post_url 2026-12-12-ai-excel-kuhaku-gyo-sakujo %}) — 「全部の列が空の行」だけに印を付け、件数を確かめてから、表の途中の空白行をまとめて消す手順を作ってもらう方法

## 自動化（VBA）

- [VBAマクロをAIに書かせる｜未経験でも業務自動化]({{ site.baseurl }}{% post_url 2026-07-20-ai-vba-macro %}) — VBA未経験でも、やりたい処理を日本語で頼むだけでマクロが手に入る方法

## グラフ作成・可視化

- [Excelのグラフ作成をAIに相談｜データに合う型の選び方]({{ site.baseurl }}{% post_url 2026-08-26-ai-excel-graph %}) — 伝えたい内容から逆算して、グラフの種類と操作手順を提案してもらう聞き方

## ほかのまとめページ

場面やテーマごとに、記事をまとめたページがほかにもあります。

- [AIメール術 完全まとめ｜お詫び・断り・催促・英語まで]({{ '/mail-guide/' | relative_url }})
- [AI×事務作業 完全まとめ｜週報・引き継ぎ・社内文書まで]({{ '/gyomu-guide/' | relative_url }})
- [AI×報告書 完全まとめ｜週報・月次・出張・ミスの報告まで]({{ '/houkoku-guide/' | relative_url }})
- [AI×総務の仕事 完全まとめ｜社内周知・取引先へのお知らせ・年末の仕事まで]({{ '/soumu-guide/' | relative_url }})
- [AI×人事評価・面接 完全まとめ｜目標設定・自己評価・面接・有給申請まで]({{ '/jinji-guide/' | relative_url }})
- [AI×広報・周知文 完全まとめ｜プレスリリース・社内報・住民向け案内まで]({{ '/koho-guide/' | relative_url }})
- [AI×年末年始の仕事 完全まとめ｜休業案内・年末の挨拶・年賀状・新年の挨拶まで]({{ '/nenmatsu-guide/' | relative_url }})
- [AI×年度末・新年度の仕事 完全まとめ｜評価・異動の挨拶・引き継ぎ・新人の受け入れまで]({{ '/nendomatsu-guide/' | relative_url }})
- [AI×介護・看護・医療の記録と連絡 完全まとめ｜申し送り・家族への連絡・院内のお知らせまで]({{ '/iryo-kaigo-guide/' | relative_url }})

---

このページで紹介した場面のほかにも、COUNTIFS・SUMIFSの複数条件集計からパワークエリまで、Excelの「日本語で頼む」実践レシピを28本まとめた本があります。**[『ExcelをAIに書かせる本』](https://www.amazon.co.jp/dp/B0H93XVJP1)**（著: イイヅカ ミナト／¥499・Kindle Unlimited会員は¥0）。

<a class="book-cta" href="https://www.amazon.co.jp/dp/B0H93XVJP1">Amazonで見る →</a>

職種を問わず使える『プロンプトの型図鑑』など他の巻もあります → **[本の一覧]({{ '/books/' | relative_url }})**

『ExcelをAIに書かせる本』がどんな人に向けた本かは、本の一覧の紹介文にまとめています → **[『ExcelをAIに書かせる本』の紹介文を読む]({{ '/books/' | relative_url }}#excel)**
