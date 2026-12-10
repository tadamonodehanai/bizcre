# スタートパック申込フォーム　MW WP Form 設置手順

作成：2026-12-09　対象：bizcre.cloud/lp/seminar-20261218/（出版記念セミナー参加者限定LP）

## 置き場所
- LP：https://bizcre.cloud/lp/seminar-20261218/（このフォルダの中身を /lp/seminar-20261218/ に置く）
- 申込ページ（WordPressの固定ページ）：https://bizcre.cloud/lp/seminar-20261218-form/

## しくみ
- 見た目のフォームはLP（静的HTML）の中にある。
- 送信ボタンを押すと、LPが裏で WordPress の申込ページ（MW WP Form を置いた固定ページ）を読み込み、合言葉（トークン）を受け取って、入力内容をそのページへ送る。
- メール送信・自動返信・データ保存は MW WP Form の設定どおりに動く。
- LPと申込ページは同じ bizcre.cloud にあるので、この形で送れる。

## 1. MW WP Form でフォームを作る
管理画面 → MW WP Form → 新規追加。タイトル：スタートパック申込（出版記念セミナー）

### 本文（そのまま貼る）
```
<p>お名前<br>[mwform_text name="name" size="40"]</p>
<p>メールアドレス<br>[mwform_email name="email" size="40"]</p>
<p>ご所属<br>[mwform_text name="organization" size="40"]</p>
<p>ご職業<br>[mwform_select name="job" children="中小企業診断士,税理士・公認会計士,社会保険労務士,経営コンサルタント,金融機関,商工会・商工会議所,その他" post_raw="true"]</p>
<p>ご質問など<br>[mwform_textarea name="note" cols="50" rows="5"]</p>
<p>[mwform_checkbox name="agree" children="同意する" post_raw="true"]</p>
[mwform_hidden name="utm"]
[mwform_hidden name="source" value="lp_seminar20261218"]
<p>[mwform_submit name="submit" value="送信する"]</p>
```
- name の値（name / email / organization / job / note / agree / utm / source）は、LP側と合わせてあるので変えない。
- 確認画面は使わない（確認ボタン [mwform_submitButton] は入れない）。

### バリデーションルール
| 項目 | ルール |
|---|---|
| name | 必須 |
| email | 必須、メールアドレス |
| job | 必須 |
| agree | 必須 |

### 完了画面メッセージ（目印の class が必要）
```
<p class="mwform-done">お申込みを受け付けました。事務局からのメールをご確認ください。</p>
```
- LPはこの `mwform-done` を見て「送信できた」と判断する。文言は変えてよいが、class は残す。
- 完了画面URLを別に設定する場合は、URLに `mwform-done` を含める（例：/lp/seminar-20261218-form/?mwform-done）。

### 管理者宛メール
- 送信先：seminar1218@bizcre.cloud（事務局で受ける先）
- 件名：【スタートパック申込】{name} 様
- 本文：
```
出版記念セミナー参加者限定スタートパックの申込がありました。

お名前：{name}
メール：{email}
ご所属：{organization}
ご職業：{job}
ご質問など：
{note}

流入：{utm}
経路：{source}

▼対応
・クラウド（プロフェッショナルプラン）3か月無料の設定
・ご質問があれば返信
```

### 自動返信メール（申込者宛）
- 自動返信メールの送信先：email
- 差出人：ＢＣＣ株式会社 ビズクリ事務局
- 件名：【ビズクリ】スタートパックのお申込みありがとうございます
- 本文：
```
{name} 様

ＢＣＣ株式会社 ビズクリ事務局です。
出版記念セミナー参加者限定「スタートパック」にお申し込みいただき、ありがとうございます。

■ 1. 講座のお申込み（55,000円・税込）
下の講座ページからお申し込みください。
決済時にクーポンコードを入力すると、割引後の金額になります。

講座ページ：https://bizcre.cloud/method/
クーポンコード：METHOD1218
（入力しない場合、割引は適用されません）

■ 2. クラウド（プロフェッショナルプラン）3か月無料
特典の設定が済みましたら、事務局から始め方をご案内します。
3営業日以内にお送りします。

お申込み期限：2027年1月31日

ご不明な点は、このメールにご返信ください。

ＢＣＣ株式会社 ビズクリ事務局
seminar1218@bizcre.cloud
```

### データベースに保存
「問い合わせデータをデータベースに保存」をオンにする（申込一覧をCSVで出せる）。

## 2. 申込ページ（固定ページ）を作る
- スラッグ：/lp/seminar-20261218-form/
- 本文：上で作ったフォームのショートコード `[mwform_formkey key="（フォームのID）"]` だけを置く。
- 検索に出さない（noindex）。
- **キャッシュの対象から外す**（キャッシュ系プラグインやサーバーのキャッシュ）。キャッシュされると合言葉が古くなり、送信できない。
- このページは、LPからの送信がうまくいかなかったときの予備の申込先も兼ねる（LPのエラー表示からリンクしている）。

## 3. LP側の設定（済み）
index.html 冒頭の設定：
```
mwFormPage:"https://bizcre.cloud/lp/seminar-20261218-form/",
mwDoneMark:"mwform-done",
```
申込ページのURLを変えた場合だけ、ここを書き換える。

## 4. 公開前のテスト
1. LP（bizcre.cloud/lp/seminar-20261218/）からテスト送信する。
2. 「お申込みありがとうございます」が表示されるか。
3. 事務局宛メールと自動返信メールが届くか。項目が全部入っているか。utm に流入元が入っているか。
4. 必須を空にして送ると、LP上で赤くなって止まるか。
5. GA4のリアルタイムで `cv_starterpack_submit` が数えられているか（測定ID G-SNRT2WS7KP は設定済み）。
6. テストデータはデータベースから削除しておく。
