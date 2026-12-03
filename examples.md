# MacroDroid Automation Examples  
Real-device verified automation recipes for Android

This document provides detailed explanations for each `.macro` file in this repository.  
All examples follow a consistent structure:

- Purpose（目的）
- Trigger（何をきっかけに動くか）
- Action（実行内容）
- Constraint（条件・誤作動防止）
- Logic（なぜこの構成なのか / 代替案）
- Notes（実機検証での注意点）
- OS Considerations（Androidバージョン差分）

---

# 📚 Example List

以下は、このリポジトリに含まれる MacroDroid マクロの一覧です。  
（※ `.macro` を追加したら、このリストに追記してください）

---

## 1. スマホの自動スクロール開始（2026-5-15）  
**File:** `スマホの自動スクロール開始（2026-5-15）.macro`  
**Article:** https://kamonomichi.com/android-auto-scroll/

### **Purpose**
広告つきのアプリを使わずに、どのアプリでも画面を自動でスクロールする。止めるときは「スマホの自動スクロール解除」を使う。

### **Trigger**
- 音量ボタンの操作：音量UPボタンの長押し（ユーザー補助サービスを使用、音量は変えない）

### **Action**
- 条件で繰り返す（While）：発動したトリガーが「音量UPボタン押した時（長押し）」である間
- UI画面操作：ジェスチャ（X500・Y1000 → X500・Y500、500ミリ秒）
- 次のアクション実行前に待機：1秒

### **Constraint**
- なし（特定のアプリだけで使いたい場合は、ここにアプリの条件を足す）

### **Logic**
- 下から上へのスワイプを、待機をはさんで繰り返すことで自動スクロールにする
- 動いているループはマクロの中から止められないため、停止は別のマクロ（自動スクロール解除）で外から無効→有効にしてリセットする

### **Notes**
- 最初は MacroDroid のホーム画面で試す（ほかのアプリの上で止まらなくなると、MacroDroid の停止スイッチを押せない）
- 音楽を聴いているときに音量UPを長押しすると、このマクロも動いてしまう

### **OS Considerations**
- 記事では Android 16 対応として配布

---

## 2. スマホの自動スクロール解除（2026-5-15）  
**File:** `スマホの自動スクロール解除（2026-5-15）.macro`  
**Article:** https://kamonomichi.com/android-auto-scroll/

### **Purpose**
「スマホの自動スクロール開始」で動いている自動スクロールを止める。

### **Trigger**
- 音量ボタンの操作：音量DOWNボタンを押した時（ユーザー補助サービスを使用、音量は変えない）

### **Action**
- マクロを有効／無効：「スマホの自動スクロール開始」を無効にする
- 次のアクション実行前に待機：1秒
- マクロを有効／無効：「スマホの自動スクロール開始」を有効にする

### **Constraint**
- なし（開始のマクロに条件を付けた場合は、同じ条件を付ける）

### **Logic**
- ループ中のマクロを無効にして止め、1秒後に有効へ戻して次も使えるようにする

### **Notes**
- 開始のマクロの名前を変えると止められなくなる（読み込んだあと、アクションのマクロ名を確認する）

### **OS Considerations**
- 記事では Android 16 対応として配布

---

## 3. 連続した電話番号拒否（2026-5-15）  
**File:** `連続した電話番号拒否（2026-5-15）.macro`  
**Article:** https://kamonomichi.com/macrodroid-call-restrictions/

### **Purpose**
指定した番号から続けてかかってくる電話を、自動で拒否する。

### **Trigger**
- 電話の着信時：電話番号を指定（見本は 000-0000-0000）

### **Action**
- 条件分岐（If）：発動したトリガーが「電話の着信時」
- 着信を拒否

### **Constraint**
- なし

### **Logic**
- 記事では、「特定の電話番号拒否」のマクロで対応できないときに使うマクロとして紹介している

### **Notes**
- 読み込んだあと、トリガーの電話番号を拒否したい番号に書き換える
- 111（線路試験受付、通話料無料）に発信すると、折り返しの着信でテストできる

### **OS Considerations**
- 記事では Android 16 対応として配布

---

## 4. 特定電話番号の着信無音（2026-5-15）  
**File:** `特定電話番号の着信無音（2026-5-15）.macro`  
**Article:** https://kamonomichi.com/macrodroid-call-restrictions/

### **Purpose**
指定した番号からの着信だけ音を鳴らさない。着信は拒否しないので、着信履歴は残る。

### **Trigger**
- 電話の着信時：電話番号を指定（見本は 000-0000-0000）
- 通話終了時：同じ電話番号

### **Action**
- 条件分岐（If）：発動したトリガーが「電話の着信時」→ サイレント（バイブOFF）を有効
- 分岐を追加（Else If）：発動したトリガーが「通話終了時」→ サイレント（バイブOFF）を無効

### **Constraint**
- なし

### **Logic**
- 拒否ではなく音だけを消すので、ふつうに着信画面が出て履歴が残る
- 通話が終わったらサイレントを解除して、元に戻す

### **Notes**
- 通話終了時の解除がないと、サイレント（バイブOFF）のまま残ってしまう
- 読み込んだあと、2つのトリガーの電話番号を書き換える
- 111（線路試験受付、通話料無料）に発信すると、折り返しの着信でテストできる

### **OS Considerations**
- 記事では Android 16 対応として配布

---

## 5. 特定の電話番号拒否（2026-5-15）  
**File:** `特定の電話番号拒否（2026-5-15）.macro`  
**Article:** https://kamonomichi.com/macrodroid-call-restrictions/

### **Purpose**
指定した番号からの着信を自動で拒否する。Android 標準のブロック機能と違い、着信履歴が残る。

### **Trigger**
- 電話の着信時：電話番号を指定（見本は 000-0000-0000）

### **Action**
- 着信を拒否

### **Constraint**
- なし

### **Logic**
- 着信画面が表示されてから拒否するので、履歴に残る（標準のブロック機能は履歴が残らない）

### **Notes**
- 読み込んだあと、トリガーの電話番号を拒否したい番号に書き換える
- ワイルドカード（* ? [ ] ! #）で、複数の番号をまとめて指定できる

### **OS Considerations**
- 記事では Android 16 対応として配布

---

## 6. smsワンタイムパスワードの自動コピー（2026-5-15）  
**File:** `smsワンタイムパスワードの自動コピー（2026-5-15）.macro`  
**Article:** https://kamonomichi.com/one-time-password-auto-save/

### **Purpose**
SMS で届いた認証コード（ワンタイムパスワード）を、受信した瞬間にクリップボードへ保存する。

### **Trigger**
- SMSの受信：送信元は［連絡先にナシ］

### **Action**
- 文字列処理：文字列の抽出（{sms_message} から (?<![\d:/.\-])\d{4,8}(?![\d:/.\-年]) の最初の一致をローカル変数 code へ）
- クリップボードに記憶：{strval=code}

### **Constraint**
- なし

### **Logic**
- SMS の本文で、前後に数字・「:」「/」「.」「-」「年」がない4〜8桁の数字を認証コードとみなす（例：「さくらの2要素認証です。認証コードは[6461498]です。」→ 6461498。2026-11 Pixel 9a・Android 17 で確認）

### **Notes**
- 記事の「￥d」は、実際には「\d」（バックスラッシュ）と入力する
- 2026-11 に作り直した版（以前の「最初の数字列」では「2要素」の「2」や日付の数字が入ることがあった）
- 送信元を指定しておくと、意図しないSMSで動くのを防げる
- 処理はスマホの中だけで完結する

### **OS Considerations**
- 記事では Android 16 対応として配布

---

## 7. イヤホンとSpotify連携の自動化（2026-5-15）  
**File:** `イヤホンとSpotify連携の自動化（2026-5-15）.macro`  
**Article:** https://kamonomichi.com/auto-play/

### **Purpose**
ワイヤレスイヤホンが接続されたら、Spotify を自動で再生する。

### **Trigger**
- Bluetooth：デバイスに接続時（見本は「すべてのデバイス」）

### **Action**
- アプリを起動：Spotify（新規で強制的に起動）
- メディアを操作：再生する（Spotify）
- 条件分岐（If）：音楽が再生中でない → もう一度「再生する」（Spotify）

### **Constraint**
- なし

### **Logic**
- アプリを開くだけでは曲が流れないので、再生の操作を送る
- それでも再生されなかったときだけ、もう一度送る

### **Notes**
- 読み込んだあと、トリガーの機器を自分のイヤホンに変える（「すべてのデバイス」のままだと、ほかの Bluetooth 機器でも動く）
- MacroDroid 5.36（2023年9月）以降、Bluetooth のトリガーにはヘルパーファイルが必要

### **OS Considerations**
- 記事では Android 16 対応として配布

---

## 8. スマホ着信点滅の自動化（2026-5-15）  
**File:** `スマホ着信点滅の自動化（2026-5-15）.macro`  
**Article:** https://kamonomichi.com/smartphone-led/

### **Purpose**
電話の着信中だけ、カメラのライト（LEDフラッシュ）を点滅させて着信を知らせる。

### **Trigger**
- 電話の着信時：誰でも（番号指定なし）

### **Action**
- 条件で繰り返す（While）：電話が着信中である間
- 次のアクション実行前に待機：70ミリ秒
- トーチをON／OFF：ON
- 次のアクション実行前に待機：70ミリ秒
- トーチをON／OFF：OFF

### **Constraint**
- なし（夜だけ光らせたい場合は、時刻の条件を足す）

### **Logic**
- カメラのLEDフラッシュは通知の設定からは制御できないため、トーチを高速でON/OFFして点滅を作る
- 着信中の間だけ繰り返すので、着信が終われば止まる

### **Notes**
- 待機時間を短くすると速く、長くするとゆっくり点滅する
- LINE 電話は通常の電話の着信とは別扱いなので、トリガーを「通知が表示された時（LINE）」にする

### **OS Considerations**
- Pixel 9a（Android 16）で検証（記事）

---

## 9. スマホ再起動の自動化（2026-5-15_Android16）  
**File:** `スマホ再起動の自動化（2026-5-15_Android16）.macro`  
**Article:** https://kamonomichi.com/smartphone-reboot/

### **Purpose**
決まった曜日・時刻に、スマホを自動で再起動する（root 不要）。

### **Trigger**
- 指定曜日(複数可)の時刻：見本は週1回・22:00（曜日と時刻は好みに合わせる）

### **Action**
- 画面をON/OFF：画面をONにする
- 次のアクション実行前に待機：1秒
- Androidショートカット：電源オプション（電源メニューを表示）
- 次のアクション実行前に待機：1秒
- UI画面操作：「再起動」をクリック

### **Constraint**
- なし

### **Logic**
- 電源メニューを開いて「再起動」の文字を押す。電源オプションのショートカットは、Android のバージョンでボタンの位置が違っても同じように使える

### **Notes**
- Android 16 では「画面をONにする」が動かないことがあり、失敗するとあとのUI操作も動かない
- 頻度は週1回〜月1回が目安（毎日はバッテリーの負担が大きい）
- 使う前に一度動かして確認する

### **OS Considerations**
- Android 16〜17 用（Android 17 はステータスバーの見た目だけが変わり、電源メニューは同じ）
- Pixel 6・Pixel 8a・Pixel 9a で使用（記事）

---

## 10. スマホ再起動の自動化（2026-5-15_Android12以前）  
**File:** `スマホ再起動の自動化（2026-5-15_Android12以前）.macro`  
**Article:** https://kamonomichi.com/smartphone-reboot/

### **Purpose**
決まった曜日・時刻に、スマホを自動で再起動する（Android 12 以前の電源メニュー向け、root 不要）。

### **Trigger**
- 指定曜日(複数可)の時刻：見本は週1回・22:00（曜日と時刻は好みに合わせる）

### **Action**
- 画面をON/OFF：画面をONにする
- 次のアクション実行前に待機：1秒
- Androidショートカット：電源オプション
- 次のアクション実行前に待機：1秒
- UI画面操作：「電源」をクリック
- 次のアクション実行前に待機：1秒
- UI画面操作：「再起動」をクリック

### **Constraint**
- なし

### **Logic**
- 電源メニューを開き、「電源」→「再起動」の順に文字を押す

### **Notes**
- 頻度は週1回〜月1回が目安（毎日はバッテリーの負担が大きい）
- 使う前に一度動かして確認する

### **OS Considerations**
- Android 12 以前用。Android 16〜17 は「スマホ再起動の自動化（2026-5-15_Android16）」を使う

---

## 11. 位置情報ON-OFFの自動化（2026-5-13）  
**File:** `位置情報ON-OFFの自動化（2026-5-13）.macro`  
**Article:** https://kamonomichi.com/macrodroid-location-automation/

### **Purpose**
決まった時刻に、位置情報のON/OFFを自動で切り替える（例：朝7:00にOFF、夕方17:00にON）。

### **Trigger**
- 指定曜日(複数可)の時刻：7:00
- 指定曜日(複数可)の時刻：17:00（見本はどちらも毎日。記事の例は月〜金）

### **Action**
- 画面をON/OFF：画面をONにする
- Androidショートカット：クイックパネル
- 次のアクション実行前に待機：1秒
- UI画面操作：「位置情報」をクリック
- 次のアクション実行前に待機：1秒
- ステータスバーの開閉：閉じる
- 画面をON/OFF：画面をOFFにする

### **Constraint**
- なし

### **Logic**
- クイックパネルの「位置情報」タイルを押すたびにON/OFFが入れ替わるので、同じ操作を朝と夕方に行う

### **Notes**
- クイックパネルに「位置情報」のタイルを出しておく（ない場合は編集から追加）
- Android 16 では「画面をONにする」が動かないことがある
- トリガーを Wi-Fi や Bluetooth の接続・切断に変えても使える

### **OS Considerations**
- 記事では Android 16 対応として配布

---

## 12. Spotifyカーナビ自動化_（2026-5-13）  
**File:** `Spotifyカーナビ自動化_（2026-5-13）.macro`  
**Article:** https://kamonomichi.com/spotify-macrodroid/

### **Purpose**
車のエンジンをかけてカーナビと Bluetooth でつながったら、Spotify を自動で再生する。

### **Trigger**
- Bluetooth：デバイスに接続時（見本は「すべてのデバイス」）

### **Action**
- アプリを起動：Spotify（新規で強制的に起動）
- 次のアクション実行前に待機：1秒
- メディアを操作：再生する（Spotify）
- 条件分岐（If）：音楽が再生中でない → 1秒待機 → もう一度「再生する」（Spotify）

### **Constraint**
- なし

### **Logic**
- アプリを開くだけでは曲が流れないので、再生の操作を送る
- それでも再生されなかったときだけ、もう一度送る

### **Notes**
- 読み込んだあと、トリガーの機器をカーナビの Bluetooth 名に変える
- 運転モード（ドライブモード）の自動ONを切り、Spotify のバッテリー最適化を「制限しない」にしておくと安定する
- Bluetooth のトリガーにはヘルパーファイルが必要

### **OS Considerations**
- 記事では Android 16 対応として配布

---

## 13. Amazon_Musicカーナビ自動化（2026-5-13）  
**File:** `Amazon_Musicカーナビ自動化（2026-5-13）.macro`  
**Article:** https://kamonomichi.com/macrodroid-amazon-music/

### **Purpose**
車のエンジンをかけてカーナビと Bluetooth でつながったら、Amazon Music を自動で再生する（Android Auto 不要）。

### **Trigger**
- Bluetooth：デバイスに接続時（見本は「すべてのデバイス」）

### **Action**
- アプリを起動：Amazon Music（新規で強制的に起動）
- 次のアクション実行前に待機：1秒
- メディアを操作：再生する（Amazon Music）
- 条件分岐（If）：音楽が再生中でない → 1秒待機 → もう一度「再生する」（Amazon Music）

### **Constraint**
- なし

### **Logic**
- アプリを開くだけでは曲が流れないので、再生の操作を送る
- それでも再生されなかったときだけ、もう一度送る

### **Notes**
- 読み込んだあと、トリガーの機器をカーナビの Bluetooth 名に変える
- 運転中に音が途切れる場合は、運転モードの自動ON（Bluetooth 接続時・運転検出時）を切る
- Bluetooth のトリガーにはヘルパーファイルが必要

### **OS Considerations**
- 記事では Android 16 対応として配布

---

## 14. Androidテザリング自動化（root化なし2026-5-13）  
**File:** `Androidテザリング自動化（root化なし2026-5-13）.macro`  
**Article:** https://kamonomichi.com/android16-tethering-automation/

### **Purpose**
車のカーナビと Bluetooth でつながったらテザリングをON、切れたらOFFにする（root 不要）。

### **Trigger**
- Bluetooth：デバイスに接続時
- Bluetooth：デバイスから切断時（見本はどちらも「すべてのデバイス」）

### **Action**
- 条件分岐（If）：発動したトリガーが「接続時」→ アプリのアクティビティを起動（設定 Settings$WifiTetherSettingsActivity）→ 1秒待機 → UI画面操作「Wi-Fi アクセス ポイントを使用する」をクリック → ホーム画面を表示
- 条件分岐（If）：発動したトリガーが「切断時」→ 同じ操作

### **Constraint**
- なし

### **Logic**
- Android 16 から、テザリングのスイッチを一般のアプリが直接切り替えられなくなったため、設定のテザリング画面を開いてスイッチを押す
- 接続時と切断時に同じスイッチを押して、ON/OFFを入れ替える

### **Notes**
- 読み込んだあと、2つのトリガーの機器をカーナビの Bluetooth 名に変える（「すべてのデバイス」のままだと、イヤホンをつないだときにも動く）
- 画面OFFでは動かない
- ボタンの文字が1文字でも違うと押せない（Android の更新で変わる可能性がある）
- 待機は最低1秒（短いと、画面が出る前に押してしまう）

### **OS Considerations**
- Android 16・17 で動作を確認（記事）
- Shizuku を使えば、標準の「テザリングのON/OFF」アクションで直接切り替えることもできる

---

## 15. Androidテザリング自動化（root化なし、トリガー1つ、2026-5-13）_  
**File:** `Androidテザリング自動化（root化なし、トリガー1つ、2026-5-13）_.macro`  
**Article:** https://kamonomichi.com/android16-tethering-automation/

### **Purpose**
トリガー1つでテザリングのON/OFFを切り替える（車以外の用途向け、root 不要）。

### **Trigger**
- 機器本体をシェイク

### **Action**
- アプリのアクティビティを起動：設定 Settings$WifiTetherSettingsActivity
- 次のアクション実行前に待機：1秒
- UI画面操作：「Wi-Fi アクセス ポイントを使用する」をクリック
- ホーム画面を表示

### **Constraint**
- なし

### **Logic**
- テザリング画面のスイッチを押すたびにON/OFFが入れ替わる
- Android 16 から、テザリングのスイッチを一般のアプリが直接切り替えられなくなったため、画面を開いて押す

### **Notes**
- シェイクは誤作動しやすい。トリガーは位置情報・Wi-Fi接続・NFC などに変えてもよい（位置情報なら「入った時」「出た時」の2つが必要）
- 画面OFFでは動かない
- ボタンの文字が1文字でも違うと押せない

### **OS Considerations**
- Android 16・17 で動作を確認（記事）

---

## 16. 休みの日は鳴らさないアラーム（2026-10_Android17）  
**File:** `休みの日は鳴らさないアラーム（2026-10_Android17）.macro`  
**Article:** https://kamonomichi.com/holiday-skip-alarm/

### **Purpose**
毎日決まった時刻（12:50）に音楽を鳴らす。ただし、カレンダーに「休み」の入った予定がある日は鳴らさない。

### **Trigger**
- 指定曜日(複数可)の時刻：月〜日すべて、12:50、「アラーム機能を使う」にチェック

### **Action**
- サウンドを再生/停止：見本は「オルゴール」（「ファイルを選ぶ」で好きな曲に変えられる）
- 選択肢つきダイアログ：中央ボタン［停止］で「サウンドを停止」

### **Constraint**
- カレンダーの予定：予定範囲外、タイトル ^.*休み.*$（正規表現を使用する）、終日の予定も含める

### **Logic**
- 休みかどうかは曜日ではなくカレンダーで判断する（休みの曜日が決まっていないシフト勤務向け）
- 「予定範囲外」＝その予定が入っていないときに条件を満たす

### **Notes**
- 題名に「休み」が入る予定（夏休み・休み（予定）・昼休みなど）はすべて休み扱いになる
- 音楽は曲が終わると止まる
- 画面ロック中は先に音楽が鳴り、解除すると［停止］のダイアログが出ている
- 読み込んだあと、条件のカレンダーを「休み」を入れるカレンダーに選び直す

### **OS Considerations**
- Google Pixel 9a（Android 17）で確認（2026-10）

---

## 17. SIM自動切替（2026-10_Android17）  
**File:** `SIM自動切替（2026-10_Android17）.macro`  
**Article:** https://kamonomichi.com/sim-auto-change-android17/

### **Purpose**
毎日決まった時刻（8:00）に、データ通信（モバイルデータ）の回線を指定の SIM（見本は Rakuten）に切り替える。

### **Trigger**
- 指定曜日(複数可)の時刻：月〜日すべて、8:00

### **Action**
- アプリのアクティビティを起動：設定 Settings$MobileNetworkListActivity（SIM 設定画面）
- 次のアクション実行前に待機：1秒
- UI画面操作：クリック（テキスト内容）「モバイルデータ」、一致、最初のx個のマッチをスキップする：2
- 次のアクション実行前に待機：1秒
- UI画面操作：クリック（テキスト内容）「Rakuten」、一致、スキップ0

### **Constraint**
- なし

### **Logic**
- Android 17 の SIM 設定画面にある「プライマリ SIM」の欄の「モバイルデータ」を押し、回線を選んで切り替える
- SIM 設定画面には「モバイルデータ」が3か所（見出し・ON/OFFのスイッチ・プライマリ SIM の欄）あるため、2つ飛ばして3つ目を押す

### **Notes**
- 読み込んだあと、アクション⑤の回線名を自分の SIM 設定画面の表示どおりに変える（1文字でも違うと押せない）
- 元に戻すマクロ（記事では 18:00 に NTT DOCOMO）は、時刻と回線名を変えて別に作る
- アクティビティは似た名前が4つあるので「List」が入ったものを選ぶ
- 画面が点灯していてロックが解除されていることが前提
- 記事は「データ SIM を自動切り替え」が OFF の状態で確認
- 画面の小さい機種では、プライマリ SIM の欄が画面の下に隠れて押せない場合がある

### **OS Considerations**
- Google Pixel 9a（Android 17）・MacroDroid 6.0 で確認（2026-10）

---

## 18. YouTube専用モード（2026-10_Android17）  
**File:** `YouTube専用モード（2026-10_Android17）.macro`  
**Article:** https://kamonomichi.com/youtube-mode/

### **Purpose**
YouTube を開いたら「通知オフ・画面つけっぱなし・自動回転ON」にし、閉じたら元に戻す。

### **Trigger**
- アプリを起動/終了：アプリを起動時、YouTube
- アプリを起動/終了：アプリを終了時、YouTube

### **Action**
- 条件分岐（If）：発動したトリガーが「アプリを起動時」
- 画面を常時ON：画面の常時ONを有効にする（画面をこのままON・無効にするまで）
- 優先モード／通知をミュート：アラームのみ許可
- 自動回転をON/OFFする：自動回転をONにする
- End If
- 条件分岐（If）：発動したトリガーが「アプリを終了時」
- 画面を常時ON：画面の常時ONを無効にする
- 優先モード／通知をミュート：全て許可する
- 自動回転をON/OFFする：自動回転をOFFにする
- End If

### **Constraint**
- なし

### **Logic**
- 開いたときと閉じたときの2つのトリガーを、条件分岐（If）の「発動したトリガー」で分けて、1つのマクロにまとめる
- YouTube は再生中なら自分で画面をつけたままにするので、画面の常時ONが役に立つのは一時停止中（コメント欄を見ているときなど）

### **Notes**
- Android 15 以上では、通知オフは MacroDroid 独自のモード（Pixel では「MacroDroid 通知ミュート」）の ON/OFF になる。自分で入れたサイレント モードはそのまま残る
- 「アラームのみ許可」でも YouTube の動画の音は出る
- 小さな窓（ピクチャー イン ピクチャー）で見ている間は「閉じた」扱いになり、通知オフと自動回転ONは解除される
- 「アプリを起動時」は、ほかのアプリやホーム画面から YouTube に戻るたびに動く
- 閉じたときに「画面の常時ONを無効にする」がないと、ほかのアプリでも画面が消えないままになる
- 一部のメーカーの機種では「画面を常時ON」が動かないことがある
- ほかのアプリで使うときは、2つのトリガーのアプリを選び直す（記事で確かめたのは YouTube だけ）

### **OS Considerations**
- Google Pixel 9a（Android 17）・MacroDroid 6.0 で確認（2026-10）

---

## 19. 特定の人のLINEだけ鳴らす（2026-11_Android17）  
**File:** `特定の人のLINEだけ鳴らす（2026-11_Android17）.macro`  
**Article:** https://kamonomichi.com/line-specific-person-sound/

### **Purpose**
マナーモード（バイブ・ミュート）やサイレント モード中でも、特定の人から LINE が届いたときだけ音を鳴らす。

### **Trigger**
- 通知：通知が表示された時、アプリ LINE、タイトルとテキストのフィルターを使い分ける、タイトル 含む「相手の名前」、テキストメッセージ (指定なし)

### **Action**
- サウンドを再生/停止：オルゴール、オーディオストリーム アラーム、完了するまで待機

### **Constraint**
- なし

### **Logic**
- LINE の通知のタイトルに出る送った人の名前で、その人のメッセージだけを見分ける
- オーディオストリームを「アラーム」にして、着信音・通知音を止めていても鳴らす

### **Notes**
- インポートしたら、トリガーのタイトルの「相手の名前」を鳴らしたい人の名前に書き換える
- Android の標準設定では LINE は「会話」として扱われず、「優先度の高い会話」で相手ごとに鳴らし分けることはできなかった
- サイレント モードの「アラームとその他の割り込み」でアラームをオフにしていると、サイレント モード中は鳴らない
- 鳴る音の大きさはアラームの音量で決まる
- 通常・バイブ・ミュート・サイレント モード・おやすみ時間のどれでも鳴り、ほかの人の LINE では鳴らなかった

### **OS Considerations**
- Google Pixel 9a（Android 17）・MacroDroid 6.0 で確認（2026-11）

---

## 20. YouTubeコメント自動翻訳（2026-11_Android17）  
**File:** `YouTubeコメント自動翻訳（2026-11_Android17）.macro`  
**Article:** https://kamonomichi.com/youtube-comment-automatic-translation/

### **Purpose**
YouTube アプリのコメント欄で、英語などのコメントの「日本語に翻訳」を自動で押し、日本語で読めるようにする。

### **Trigger**
- 画面コンテンツ：画面に表示された時、アプリ YouTube、一致オプション テキスト内容、一致する文字列「日本語に翻訳」

### **Action**
- 条件で繰り返す（While）：条件を満たす限り繰り返す、条件 実行中のアプリ（フォアグラウンドで実行中・どちらかの仕組みを使用・YouTube）
- UI画面操作：クリック、テキスト内容 含む「日本語に翻訳」
- 次のアクション実行前に待機：1秒
- [繰り返し]を終了

### **Constraint**
- なし

### **Logic**
- トリガーは「日本語に翻訳」が画面に出たときに1回だけ発動するので、繰り返しの中で押し続けて、表示されたコメントを順に翻訳する
- 繰り返す条件を「YouTube がフォアグラウンド」にして、YouTube を閉じたら止まるようにする
- 1秒の待機で、休みなく押し続けないようにする

### **Notes**
- MacroDroid のユーザー補助サービス（MacroDroid と MacroDroid UI画面操作）が ON になっている必要がある
- 動画の下に出るコメントのプレビューは翻訳されない。コメント欄を開くと翻訳される
- 「原文を見る」を押しても、すぐに翻訳し直される。原文を読むときはマクロを止める

### **OS Considerations**
- Google Pixel 9a（Android 17）・MacroDroid 6.1.5 で確認（2026-11）

---

## 21. 侵入者写真（2026-11_Android17）  
**File:** `侵入者写真（2026-11_Android17）.macro`  
**Article:** https://kamonomichi.com/intruder-photo/

### **Purpose**
スマホのロック解除で PIN を間違えた人の顔をフロントカメラで撮り、写真と場所をメールで受け取る（侵入者写真）。

### **Trigger**
- ログイン失敗時：失敗回数 1、試行時間 1分

### **Action**
- 写真を撮る：フロントカメラ、カメラアイコンを非表示、全てのファイルへのアクセスで /storage/emulated/0/MacroDroid/Photos に保存、カスタム ファイル名 intruder
- 位置情報を強制的に更新：完了するまで待機、タイムアウト 30秒
- 次のアクション実行前に待機：5秒
- メールを送る：Gmailアカウント、添付 /storage/emulated/0/MacroDroid/Photos/intruder.jpg、本文に {last_loc_link} と {last_loc_age_timestamp}

### **Constraint**
- なし

### **Logic**
- 写真を決まった名前で保存し、そのパスをメールに添付する（マジックテキストに写真の項目はない）
- 待機5秒は、写真の保存が終わる前にメールが出ないようにするため（待機なしでは本文だけのメールが届いた）

### **Notes**
- インポートしたら、「メールを送る」の宛先「★」を写真を受け取るメールアドレスに書き換える
- 指紋の失敗では動かない。PIN の入力に進んで PIN を間違えたときに撮影される
- 「カメラアイコンを非表示」にしても、撮影中は Android のカメラ使用中の表示（緑の点）が出る
- 写真は毎回同じ名前で上書きされるので、残したいときは届いたメールを消さない
- PIN を1回間違えてから約13秒で、写真付きのメールが届いた

### **OS Considerations**
- Google Pixel 9a（Android 17）・MacroDroid 6.0 で確認（2026-11）

---

## 22. 楽天Linkでかけ直す（2026-11_Android17）  
**File:** `楽天Linkでかけ直す（2026-11_Android17）.macro`  
**Article:** https://kamonomichi.com/macrodroid-rakuten/

### **Purpose**
カーナビやスマホの電話アプリからの発信を、自動で楽天Linkからかけ直す（Bluetooth 接続中だけ）。

### **Trigger**
- 電話の発信時：電話番号を選択（正規表現を使用する）^(\+81 ?|0)(?!120|800|570|180|990)[1-9][0-9 -]{8,13}$

### **Action**
- 着信を拒否（発信中の電話も切れる）
- インテントを送信：Activity / android.intent.action.DIAL / パッケージ jp.co.rakuten.mobile.rcs / クラス jp.co.rakuten.mobile.rcs.common.IntentReceiverActivity / データ tel:{call_number}
- 次のアクション実行前に待機：2秒
- UI画面操作：クリック XY座標（540,2226）

### **Constraint**
- Bluetooth デバイスに接続あり（デバイス指定なし。取り込んだら自分の車の Bluetooth を選び直す）

### **Logic**
- 普通の電話の発信を切り、同じ番号を楽天Linkのダイヤル画面に送って発信ボタンを押す
- android.intent.action.CALL では白い画面で止まったため、DIAL で開いてから押す
- Android 17 では Premium Dialer で楽天Linkに切り替わらなくなったため、MacroDroid だけで切り替える

### **Notes**
- 対象は携帯（090・080・070）と固定電話の番号だけ。110・119 などの3桁、0120・0800・0570・0180・0990 は対象外。トリガーを「誰でも」にしない（緊急通報を切ってしまう）
- 普通の電話の発信が一瞬（試したときは0.3〜0.5秒）出る
- 発信ボタンの座標は Pixel 9a の値。機種や楽天Linkの更新で変わる
- 実車のカーナビでは未確認（Bluetooth イヤホンで確認）

### **OS Considerations**
- Android 17（Pixel 9a・楽天Link 4.0.2）で動作を確認（記事）

---

## 23. YouTubeを閉じたらSpotifyを戻す（2026-11_Android17）  
**File:** `YouTubeを閉じたらSpotifyを戻す（2026-11_Android17）.macro`  
**Article:** https://kamonomichi.com/spotify-resume/

### **Purpose**
YouTube を閉じたとき、変数「Spotifyを戻す」が True なら Spotify を再生し、変数を False に戻す（「YouTubeで止まったSpotifyを覚える」と組で使う）。

### **Trigger**
- アプリを起動/終了：アプリを終了時（YouTube）

### **Action**
- 次のアクション実行前に待機：1秒
- メディアを操作：メディアセッションのコントロール・再生する（Spotify）
- 変数を設定：グローバル変数「Spotifyを戻す」を False

### **Constraint**
- 変数：Spotifyを戻す = True

### **Logic**
- 1つのマクロで「YouTube を閉じるまで待つ」形にすると、YouTube を開いて少しあとに動画を再生したとき閉じたことを拾えなかったため、2本に分けた
- False に戻さないと、次に YouTube を閉じたときも Spotify が鳴る

### **Notes**
- 「メディアセッションのコントロール」には MacroDroid の「通知へのアクセス」の許可が必要
- YouTube が小窓で続いていても、ホームに戻った時点で Spotify が再生された
- YouTube 以外のアプリでは試していない

### **OS Considerations**
- Android 17（Pixel 9a・MacroDroid 6.2.9・Spotify 9.2.2・YouTube 21.47）で動作を確認（記事）

---

## 24. YouTubeで止まったSpotifyを覚える（2026-11_Android17）  
**File:** `YouTubeで止まったSpotifyを覚える（2026-11_Android17）.macro`  
**Article:** https://kamonomichi.com/spotify-resume/

### **Purpose**
YouTube を見ている間に Spotify が止まったら、グローバル変数「Spotifyを戻す」を True にして覚えておく（「YouTubeを閉じたらSpotifyを戻す」と組で使う）。

### **Trigger**
- 音楽/サウンド再生：停止時・一部の選択アプリのみ（Spotify）＋トリガーの条件 実行中のアプリ：フォアグラウンドで実行中（YouTube）

### **Action**
- 変数を設定：グローバル変数「Spotifyを戻す」（真偽）を True

### **Constraint**
- 

### **Logic**
- YouTube は音を丸ごと取るので、閉じても Spotify は自分で再生に戻らない（X・Googleフォトは少しの間だけなので戻る）
- YouTube を開く前から Spotify を止めていた場合は変数が True にならず、閉じても鳴らない

### **Notes**
- 2本とも取り込む。変数「Spotifyを戻す」は取り込むと作られる
- アプリを選ぶには MacroDroid に「通知へのアクセス」の許可が必要（画面の説明より）
- YouTube を開いている間に自分で Spotify を止めても True になり、閉じると再生される

### **OS Considerations**
- Android 17（Pixel 9a・MacroDroid 6.2.9・Spotify 9.2.2・YouTube 21.47）で動作を確認（記事）

---

## 25. Spotifyでサビだけ流す（2026-12_Android17）  
**File:** `Spotifyでサビだけ流す（2026-12_Android17）.macro`  
**Article:** https://kamonomichi.com/spotify-sabi/

### **Purpose**
曲が変わるたびに、サビのころまで音を消して、サビを少し聞いたら次の曲へ進める（Spotify にはサビへ飛ぶ機能も早送りもないため、音量で「サビだけ聞こえる」ようにする）。

### **Trigger**
- メディアトラック変更

### **Action**
- 待機アクションを中止する：[このマクロ]・他のインスタンスのみ（このインスタンスは継続）
- 音量を変更：メディア／音楽の音量 0%
- 次のアクション実行前に待機：1分
- 音量を変更：メディア／音楽の音量 30%
- 次のアクション実行前に待機：30秒
- メディアを操作：メディアセッションのコントロール・次へ進む（Spotify）

### **Constraint**
- 「次へ進む」のアクションだけに：音楽メディアの再生状態 = メディア再生中である（アプリどれでも）

### **Logic**
- 最初に「他のインスタンスのみ」で前の曲の待ち時間を取り消すので、途中で自分で曲を飛ばしても前の曲の待ち時間が残らない
- 「次へ進む」に再生中の条件を付けないと、一時停止しても待ち時間のあとに次の曲が始まってしまう
- 次の曲に進むとまたトリガーが動き、同じ流れをくり返す

### **Notes**
- 1分・30秒・30%は目安。サビの位置や、ふだんの音量に合わせて変える
- トリガーにアプリの指定がないので、ほかのアプリで曲が変わったときも音量が0になる。聞くときだけマクロをオンにする
- 音量が0の間にマクロをオフにすると、音量は0のまま残る
- 「メディアセッションのコントロール」には MacroDroid の「通知へのアクセス」の許可が必要
- Spotify の無料プランでは試していない

### **OS Considerations**
- Android 17（Pixel 9a・MacroDroid 6.2.9・Spotify Premium）で動作を確認（記事）

---

## 26. LINEの通知をAIで要約（2026-12_Android17）  
**File:** `LINEの通知をAIで要約（2026-12_Android17）.macro`  
**Article:** https://kamonomichi.com/notification-ai-summary/

### **Purpose**
LINE の通知が届いたら、スマホ内の AI（Gemma 4 E2B）で20文字ほどの1行に要約し、送った人の名前をタイトルにして通知に出す（Pixel 9a のように標準の「通知の要約」がない機種向け）。

### **Trigger**
- 通知が表示された時：内容の指定なし（LINE）

### **Action**
- AI LLMクエリ：スマホ内（ダウンロード済みモデル）Gemma 4 E2B・クエリー「次の通知を20文字以内の日本語1行に要約してください。日付・時刻・数字は省かずに残してください。要約だけを答えてください。通知：{not_title} {notification}」・最大出力トークン 128・温度 1.0・出力変数 youyaku（ローカル変数）
- 通知を表示：タイトル {not_title}・本文 {lv=youyaku}

### **Constraint**
- 

### **Logic**
- {not_title} に送った人の名前、{notification} に本文が入るので、両方を AI に渡す
- 「日付・時刻・数字は省かずに残して」を足す前は、予約の日時が要約から消えることがあった

### **Notes**
- 取り込んだあと「AI LLMクエリ」を開いて Gemma 4 E2B（2.6 GB）をダウンロードし、OK で閉じてマクロを保存する
- API キーは要らない（スマホの中で動く）
- LINE が届いてから要約の通知まで約5〜8秒（ロック中・画面オフでも動いた）
- ロック画面の通知が「コンパクト」の Pixel では、要約の通知はたたまれる。通知の欄を開けば読める
- 要約は目安。20文字に収めるために途中で切れることがある。元の LINE の通知も残る
- LINE 以外のアプリ・グループのトーク・スタンプや画像だけのメッセージでは試していない

### **OS Considerations**
- Android 17（Pixel 9a・MacroDroid 6.2.9・LINE）で動作を確認（記事）

---

# 🧠 Author

**Kamo**  
MacroDroid Specialist / Android Automation Expert  
https://kamonomichi.com/

---

# 📄 Notes

- `.macro` ファイルを追加したら、この `examples.md` に追記してください。
- すべての例は **実機検証済み** で、再現性を重視しています。