# 深夜2時のコンビニ・サバイバル

腹ペコ幽霊の大群から逃げ回る、ドラッグ移動＋自動攻撃のサバイバルゲーム。
単一HTML（`index.html`）だけで動きます。GitHub Pages: https://ryoya0320.github.io/coin-daisakusen/

## 遊び方
- ホームからステージ（全60個・全10章）を選んで出勤。章ごとに開閉でき、「つぎはここ」の章が最初に開く。制限時間まで生き残ればクリア。
  ステージごとにギミック（タイムセール／強風／雷雨／氷の床／停電・暗闇／熱々ゾーン／
  電車通過／磁気嵐／閉店アナウンス／毒霧／隕石雨／重力異常）、敵構成（魔女・UFO・ドラゴンの遠距離攻撃、ロボ・ゾンビ・クラゲ・ミミック・黒騎士等）、
  ボス技（突進・弾幕・召喚・爆発ゾーンの予告付き）が変わります。
  敵を倒すと必殺フィーバーがたまり、宝箱ではリスクと報酬のイベント選択、
  シナジーが揃うと進化カード、ホームにはミッション報酬があります
- エリアは画面よりずっと広く、カメラが追いかけます。右下にミニマップあり
- 宝石を集めてレベルアップし、強化カードを1枚選ぶ（成長はゆっくりめ）
- 技は武器ガチャではなく「技工房」で作る。技名（任意）と技の内容を自由文で書き、
  「AI鑑定」で文章を現象規模（火の玉＜雷・爆発＜隕石＜ブラックホール・時間停止）／
  対象範囲（1体＜周り＜画面全体＜全て・世界）／殺傷力（弱らせる＜倒す＜ワンパン・即死）／
  頻度（1回＜何個も＜連射・無限）の意味の組み合わせで評価し、強化語（超・災害・最強など）は
  倍率、弱化語（小さな・少し・1つなど）は割引、強い要素が重なると相乗で跳ね上がる。
  連射・無限などクールタイムが短い技は性能を下げず価格へ上乗せする。鑑定画面には
  「ブラックホール級／全て／ワンパン／連射」のような鑑定理由も表示される。
  例文チップ11個（弱い・普通・氷・毒・コンビニ風・召喚・変な技・回復・強い・最強級）を
  タップすると技名と内容が入力欄に入り、そのまま鑑定できる。
  例生成ではF〜LR（F/E/D/C/B/A/S/SS/SSS/UR/LR）のランクを選べる
  （初期選択はS、選択はこの端末に保存）。SSSの上にはUR（112点以上・
  十数万コイン級・金〜虹色）とLR（128点以上・数十万コイン級・虹色）が
  あり、因果・概念・存在消去・多元宇宙・神を滅ぼす級の言葉を重ねると
  到達する。威力・範囲もSSSよりはっきり上になる。
  「Sランクの例をAI生成」のようにボタン名も選択に合わせて変わり、押すと
  選んだランクちょうどの技の例をその場で自動生成して技名と内容を入力欄に入れる
  （内部鑑定でそのランクになるまで再生成するので、ズレたランクは出ない。
  弱いランクは小さく少しだけの文章、強いランクは災害級の文章になる）。
  生成した例は履歴としてこの端末に保存され、過去に生成した例・例文チップ・
  購入済みの技・現在の入力とは一度もかぶらない（閉じて開き直しても有効）。
  選択中ランクの価格目安と、生成直後の予想ランク・価格・生成件数も表示される。
  単一HTMLに外部AI APIキーを埋め込まないため鑑定は端末内の決定的なエンジンで、
  同じ文章は必ず同じ鑑定結果・価格になる（再鑑定で安くできない）。
  購入済みの技は購入時点の価格・性能のまま守られ、鑑定の調整で勝手に変わらない。
  弱い技は数十コイン、災害級は数万コイン。鑑定結果を見てからコインで購入でき、
  残高不足は明示される。購入した技はコレクション（最大40個）に保存され、最大2つまで装備できる。
  プレイ中は左下の装備技ボタン（クールタイム残り表示付き）で発動し、技名が短く表示される。
  効果は実際のゲーム内挙動・色・範囲・状態異常（燃焼／凍結／毒／連鎖／吹き飛ばし／
  吸い込み／回復／シールド／時間停止／召喚など）に反映される
- 自作技には熟練度がある。使って当てる・倒すほど熟練EXPがたまり、Lv.100まで上がる。
  称号は見習い→修行中→熟練→熟達→達人→極み→超極み→神域と変わり、レベルが上がると
  威力・範囲・効果時間が少しずつ伸び、クールタイムが少し短くなる。
  節目（Lv.10範囲拡大／25威力アップ＋二重発動／50威力大アップ＋CT短縮／
  75効果時間・範囲強化／100神域で最大強化）で追加効果や演出が強化される。
  技工房／コレクションで各技のレベル・熟練EXPバー・次のレベルまで・総使用回数・
  撃破数・現在の威力等が見え、プレイ結果画面でもそのランの熟練度の伸びが分かる
- EX専用技 No.1001「万象喰らい ― 零界終焉ブラックホール」がある（表示ナンバーは
  武器カタログNo.1〜1000の次の1001。表示と検索専用で、`weaponBits`/`weaponLevels`・
  内部ID・セーブ形式には影響しない。コレクション検索で「1001」「No.1001」でも引ける）。
  購入・例生成・通常鑑定では入手できず、付与されたアカウントでログインした時だけ
  表示・装備・発動できる（表示名では判定しない。管理者なら誰でも自動付与、でもない）。
  付与経路は2つ：(1) 本人専用フラグ `admins/{本人のuid}.exclusiveSkill: true`
  （Firebaseコンソールでのみ付与。本人1人に限定され、ログイン時に自動付与）、
  (2) 管理画面→ユーザー管理からの手動付与（付与記録 `exclusiveGrants/{対象uid}` を
  管理者だけが書ける。自分自身への付与・取り消しも可能）。
  付与されると技工房コレクションの一番上にNo.1001付きでEX専用として固定表示され、未装備なら
  装備導線が出る。コレクション上限40個の内側で扱い、満杯の自動付与では勝手に
  技を消さずバナーで知らせる（1つ削除すると自動で入る）。手動付与で満杯の場合は
  確認ダイアログで、削除して入れ替える技名を出してから付与する。
  持続5秒・クールダウン3秒で（ほぼ常時展開できる）、発動中は敵・敵弾・爆発ゾーンなどHPを減らすものを
  全てブラックホールへ吸い込んで無効化し、吸収に応じて回復、終了時に大爆発する。
  宝石・アイテムの吸い寄せ、時間停止、状態異常解除、シールドも付く。
  ゲスト・一般ユーザー・付与されていない管理者には技名や詳細を出さず、
  技工房／コレクションに付与条件だけを表示する
- 武器は「武器工房」で自分で作れる。武器名（任意）と説明の自由文＋絵を
  AI鑑定し、ランク（F〜LR）・攻撃力・攻撃間隔・射程・貫通・会心率・
  特殊効果（爆発／雷連鎖／凍結／燃焼／毒／衝撃波／HP吸収）・コイン価格・
  鑑定理由が決まる。同じ文章・同じ絵は同じ結果で、連射×全画面×ワンパンの
  組み合わせは価格へ厳しく上乗せする。購入すると自作武器（最大40個）として
  所有でき、通常武器と同じく装備して通常攻撃に使える。装備画面の
  武器コレクションに自作武器も出て、戦闘力比較・検索・絞り込み（自作／
  レアリティ）ができる。使って倒すほど熟練EXPがたまりLv.100まで育ち、
  性能が伸びる（節目強化あり）。例文チップ8個と、ランクを選んで
  重複なしで例を自動生成する機能も技工房と同じく付いている
- 技工房・武器工房どちらも「絵を描いて作る」に対応。指で描けるキャンバス
  （色12色・太さ3段階・消しゴム・全部消す・1つ戻す）があり、描いた絵が
  その武器／技のアイコン・見た目になる（コレクション・装備中表示・
  プレイ中の弾／エフェクトにも反映）。AI鑑定は文章＋絵の両方を見て、
  絵の色（赤=炎・青=水・水色=氷・黄=雷・紫=闇・緑=毒・白金=光など）と
  描き込み量・線の長さ・色数・大きさから属性と強さの一部が決まり、
  鑑定理由にも「絵から○○属性」と出る。絵だけでも鑑定・購入でき
  （名前は自動生成）、文字だけでも従来どおり作れる。絵は圧縮ストローク
  （1つ約1.8KB以下）でローカル＋クラウドに保存する
- 見た目は属性（炎・氷・雷・闇・光・毒・水・風・地）×武器の形
  （剣・槍・弓・銃・杖・鎌・拳など）×レアリティで変わる。アイコンは
  属性グラデーションのSVG＋漢字で、SSRは金の輝き、URはオーラと粒子、
  LRは虹色の輝きが付く。弾・斬撃・技エフェクトも属性ごとに形が変わり
  （炎は燃え上がる、氷は結晶、雷は稲妻、毒は泡、光は柱、闇は渦、
  隕石は落下軌跡、ビームは光線、回復は緑の光、時間停止は画面の色変化）。
  専用技No.1001のブラックホールは黒い中心・降着円盤の光の輪・
  渦巻いて吸い込まれる粒子と光の筋・重力レンズっぽいリング・
  吸い込まれる敵と弾が伸びる演出・終了時の大爆発付き。
  プレイヤーの攻撃では敵はノックバックしない（自作武器でも同じ。
  ブラックホールの引き寄せは技の仕様として残る）
- 店員は店員ガチャ（全12人・1回150コイン／宝石15個）。排出率はSSR 3%／SR 12%／R 30%／N 55%
  （10連はR以上1つ確定、プレイヤーLv.3解放）。ダブるとレベルアップ（最大Lv.5）、
  Lv.5ダブりは60コイン返還。通常攻撃の武器カタログ（全1000種）は
  装備画面のコレクションで装備でき、管理者付与もできる
- ステージを遊ぶとプレイヤーレベルが上がり、称号・報酬・解放要素（Lv.3で店員ガチャ10連）が付きます


## ステージ60化（2026-12-18）
- 全18ステージ → 全60ステージ・全10章。第4章「店の裏側」（冷凍庫の最奥・バックヤード・本部ビル）、
  第5章「眠らない街」（駐車場の向こう・商店街裏通り・夜景タワー）、第6章「夜の幹線」（高速SA・港・海底トンネル）、
  第7章「極限の売店」（雪山・氷河・溶岩洞窟・オーロラ高原）、第8章「星空の配送網」（月面・火星・ブラックホール近傍店）、
  第9章「異世界コンビニ」（魔王城売店・浮遊島・龍の宝物庫）、第10章「真・終焉編」（裏コンビニ〜真・終焉コンビニ宇宙本店）
- 新敵: クラゲ／ミミック／UFO／ドラゴン／黒騎士。新ギミック: 毒霧／隕石雨／重力異常。
  ボスは章ごとに新しい技（渦巻き弾幕・包囲爆発・十字弾幕、全部予告付き）と見た目（王冠・光輪・結晶・メカ・翼・角・幽霊）が増える
- 難易度はSTAGE18から緩やかに伸ばし（敵HP倍率40→約718、報酬3,000→約35,000コイン）、
  敵の速度・接触ダメージ・出現数には上限を付けて即死級にしない
- 既存セーブのクリア・星・解放はそのまま保持。全18クリア済みの人はSTAGE19からすぐ遊べる
  （解放はクリア済み星からも復元する）
- ミッションに第4〜10章クリア・星60/120/180個を追加
- **Firestoreルールの再公開が必要です**（unlocked<=60、stars<=60件、missions<=64件）。
  再公開まではクラウド保存が旧上限（18ステージ分）に自動で収まり、STAGE19以降の進行と
  自作武器はこの端末のバックアップに残って、再公開後の次の保存でクラウドへ移ります

## アカウントとセーブ
- ゲストのまま遊ぶと、この端末にローカルセーブされます
- アカウントを作成／ログインすると、コイン・自作技と熟練度・ステージ進行・プレイヤーレベルが
  ゲーム専用 Firebase プロジェクト `konbini-survival` の Firestore にクラウド保存され、
  別の端末でも続きから遊べます（新規アカウントにはゲストの進行が引き継がれます）
- ログイン中はゲストのローカルセーブを上書きしません。ログアウトするとゲストの続きに戻れます
- 自作技は `customSkills`（最大40個。技名16文字・文章120文字まで、ランク・価格・
  熟練Lv/EXP・使用/命中/撃破数・絵の圧縮ストローク）と `equippedSkills`
  （装備中、最大2個）、自作武器は `customWeapons`（最大40個。武器名・文章・絵・
  ランク・価格・性能・熟練Lv/EXP・使用/命中/撃破数）で保存します
  （セーブ形式 `saveVersion: 4`）。技・武器の性能は読み込み時に文章と絵から
  再鑑定して決めるため、保存値を書き換えても威力は変わりません
  （購入時点の価格・性能は守られます）。入力文はHTMLとして解釈されないよう
  エスケープして表示します
- 武器1000種の所有は `weaponBits`（1000bitを16進250文字）と `weaponLevels`
  （Lv.2以上の武器だけ `番号:Lv` の疎な文字列）で保存します。全1000種Lv.5でも約6KBです。
  旧形式（`weapons` マップ・最大37種）と v2／v3 形式のセーブは、
  そのまま引き継いで v4 へ自動移行します（既存の武器・自作技・専用技は壊れません）
- パスワードは Firebase Auth が管理し、アプリ側では保存しません
- `index.html` 内の Firebase Web 設定（apiKey など）は公開前提のクライアント設定で、
  秘密鍵ではありません。アクセス制御は下の Firestore セキュリティルールで行います

## 管理者画面
- 管理者はこのゲーム専用の管理者アカウントのみ。一般ユーザーの登録では管理者になれません
- 管理者判定は Firestore の `admins/{uid}` ドキュメントの存在、または
  Firebase Auth のカスタムクレーム `admin: true` で行います
- 管理者でログインした時だけホームに「管理」タブが出ます。管理画面は film の Admin と
  同じ雰囲気（ピンク基調・白カード・角丸24px・コンパクト・角丸四角ボタン）で、
  概要／ユーザー／お知らせ／ガチャ／設定タブに整理されています。
  ユーザー検索・コイン／宝石付与・ステージ解放・セーブリセット・BAN／解除・
  お知らせ投稿・ガチャ確率確認ができ、テーマ（ピンク／ライト／ブルー／ダーク）は
  この端末に保存されます
- ユーザー管理では特定プレイヤーを選んで武器も付与できます。武器は名前・ID・No.と
  レアリティで検索／絞り込みでき、20種ずつ段階表示します。付与レベルはLv.1〜5で、
  確認ダイアログにプレイヤー・武器・レアリティ・付与レベルを表示します。未所有なら
  新規追加、所有済みなら指定レベルまで上げ、指定以下なら現在のレベルを維持します
  （レベルは下がりません）。付与はトランザクションで最新セーブへ反映し、
  `weaponBits` / `weaponLevels` を更新します。旧形式セーブは付与と同時に新形式へ
  移行します。この機能に新たなFirestoreルール変更は不要で、既存の管理者更新権限と
  v2セーブ検証（`weaponBits` / `weaponLevels` 対応ルールの公開）が前提です
- ユーザー管理では特定プレイヤーを選んで専用技（No.1001・EX）も付与・取り消しできます。
  「専用技を付与（No.1001・EX）」は武器付与より上（コイン／宝石付与の近く）に出て、
  武器検索で「1001」「No.1001」と検索しても専用技の付与カードが出ます。
  対象・技名・No.1001・EX専用・持続5秒・CT3秒・現在の所有状態・
  コレクション数を確認ダイアログで出してから付与します。所有済みなら熟練Lv.を表示して
  重複付与しません。付与は付与記録 `exclusiveGrants/{uid}` と対象セーブの両方へ書き、
  対象が開き直すとコレクション最上部に表示されます。概要タブには自分の付与状態も出ます
- クライアントからは `admins` コレクションへ一切書き込めないため、
  アプリ内操作で自分を管理者にすることはできません。本人専用フラグ
  `exclusiveSkill: true` もコンソールからのみ付けられます

## セットアップ手順（Firebase 側で必要な作業）

### 現在の状態（2026-12-18 時点）
- 武器工房（自作武器＋AI鑑定＋熟練Lv.100）と、技工房・武器工房の
  お絵描き作成が入り、セーブ形式が `saveVersion: 4`
  （v3 の内容＋`customWeapons`）に変わりました。
  **Firestoreルールの再公開が必要です**（下の手順1）。
  再公開までは、ログイン中のクラウド保存は v3 形式へ自動フォールバックし、
  進行データはクラウドに保存され続けます。自作武器だけはこの端末の
  バックアップに残り（画面の保存状態に表示）、再公開後の次の保存で
  クラウドへ移行します。ゲストのローカルセーブと自作技の絵は
  再公開前でもそのまま保存できます。
- 専用技に表示ナンバー No.1001 を付け、管理画面の付与欄を武器付与より上へ移しました。
  付与判定はサーバーから直接読み直し（キャッシュの古い「なし」で付与されない対策）、
  `exclusiveSkill` の型ゆれ（boolean／文字列 "true"／1）も受け付け、タブ移動・
  アプリ復帰時にも再確認します。**この変更にFirestoreルールの再公開は不要です**
  （`admins/{uid}` は本人が読めるルールが既に公開済みのため）。
- 専用技（EX）の付与判定を表示名依存から付与記録方式へ変更しました。
  **Firestoreルールの再公開が必要です**（`exclusiveGrants` 対応。手順1）。
  再公開までは、一般プレイヤーへの手動付与は付与記録を書けず失敗します
  （画面に理由が出ます）。管理者アカウントへの付与（自分自身含む）は
  セーブ側で効くため、再公開前でも使えます。
- 本人への自動付与には、Firebaseコンソールで `admins/{本人のuid}` に
  `exclusiveSkill`（boolean）= `true` を付けてください（手順3の補足）。
  付けなくても、管理画面→ユーザー管理で自分を選んで手動付与すれば使えます。
  film の `futari-infinity` プロジェクトは触りません（対象は `konbini-survival` のみ）。

### 以前の状態（2026-12-17 時点）
- 技工房（自作技＋AI鑑定＋熟練Lv.100）が入り、セーブ形式が
  `saveVersion: 3`（v2 の内容＋`customSkills` / `equippedSkills`）に変わりました。
  **Firestoreルールの再公開が必要です**（下の手順1）。再公開までは、ゲストの
  ローカルセーブは通常どおり使えますが、ログイン中のクラウド保存は旧ルールに
  弾かれて権限エラーになります（既存クラウドセーブの読み込みは可能で、
  再公開後の次の保存で v3 へ自動移行します）。
- 武器ガチャが全1000種（LR/UR入り・天井付き）になり、セーブ形式が
  `saveVersion: 2`（`weaponBits` / `weaponLevels` / 天井カウンタ）に変わりました。
  `firestore.rules` と下のルール全文は新形式対応に更新済みですが、
  **この変更はFirebaseコンソールでルールを再公開するまで本番に反映されません。**
  再公開までは、ゲストのローカルセーブは通常どおり使えますが、新形式のクラウド保存は
  旧ルールに弾かれて権限エラーになります（既存クラウドセーブの読み込みと移行判定は可能で、
  再公開後にログインし直すか次の保存で自動移行します）。
  下の手順1で最新ルールを貼り直して「公開」してください。
  新ルールは移行期間として旧形式（`weapons` マップ・40件まで）も受け付けます。
- Firebase プロジェクト `konbini-survival` 作成済み、Web アプリ登録済み
- Authentication: メール／パスワードと Google を有効化済み
- 承認済みドメインに `ryoya0320.github.io` を追加済み
- Firestore: asia-northeast1、本番環境モード。18ステージ／ミッション／武器37種時点の
  ルールは公開済みで、管理者アカウントへの権限付与も済んでいます
  （上記の1000種対応ルールだけ再公開待ちです）

### 手順1: Firestore ルールを公開する
1. Firebase コンソールでプロジェクト `konbini-survival` を開く
2. 「Firestore Database」→「ルール」タブを開く
3. 既存のルールをすべて消し、下の「Firestore セキュリティルール全文」
   （リポジトリの `firestore.rules` と同じ内容）を貼り付ける
4. 「公開」を押す

### 手順2: 自分の管理者用アカウントを作る
1. ゲーム（https://ryoya0320.github.io/coin-daisakusen/）で
   「アカウント作成」から、管理者として使うメールアドレスで登録する
   （パスワードはチャット等に書かないこと）
2. Firebase コンソール →「Authentication」→「ユーザー」で、
   そのアカウントのユーザー UID をコピーする

### 手順3: 管理者権限を付与する（コンソールからのみ）
1. Firebase コンソール →「Firestore Database」→「データ」タブを開く
2. 「コレクションを開始」でコレクションIDに `admins` と入れる
3. ドキュメントIDに手順2でコピーした UID を貼り付ける
4. フィールドは空でもよいが、メモとして `role`（文字列）= `admin` を入れると分かりやすい
5. 保存する

これで、そのアカウントでログインし直す（またはページを再読み込みする）と
ホームに「管理」タブが表示されます。管理者を増やす場合も同じ手順で、
相手の UID のドキュメントを `admins` に追加してください。
管理者をやめさせる場合は、そのドキュメントを削除します。

補足（専用技の本人専用フラグ）: 本人1人だけに専用技を自動付与したい場合は、
本人の `admins/{uid}` ドキュメントにフィールド `exclusiveSkill`（boolean）=
`true` を追加してください。他の管理者には付きません。外す場合は
`exclusiveSkill` を `false` にするか削除します（管理画面からの取り消しでは外れません）。

### 補足
- Google ログインを使うドメインが増えたら、Firebase コンソール →
  「Authentication」→「設定」→「承認済みドメイン」に追加してください
  （メール／パスワードのログインはドメイン追加なしで使えます）
- ルールを変更したくなったら `firestore.rules` とこの README の両方を更新し、
  コンソールで再公開してください

## Firestore セキュリティルール全文

```

rules_version = '2';

// 深夜2時のコンビニ・サバイバル（Firebaseプロジェクト: konbini-survival）
// - 一般ユーザーは自分の users/{uid} だけ読み書きできる
// - 管理者は admins/{uid} ドキュメントが存在する人、または
//   カスタムクレーム admin:true の人だけ。全ユーザーを管理できる
// - admins コレクションはクライアントから一切書き込めない
//   （管理者付与は Firebase コンソール / Admin SDK からのみ）。
//   本人専用フラグ exclusiveSkill: true も admins/{本人のuid} に
//   コンソールからのみ付ける（付けた本人1人だけに専用技が自動付与される）
// - exclusiveGrants/{uid} は専用技（EX）の手動付与記録。
//   書けるのは管理者だけ、読めるのは本人と管理者だけ
// - お知らせ announcements/current は誰でも読めるが、書けるのは管理者だけ
service cloud.firestore {
  match /databases/{database}/documents {

    function signedIn() {
      return request.auth != null;
    }

    function isAdmin() {
      return signedIn() &&
        (request.auth.token.get('admin', false) == true ||
         exists(/databases/$(database)/documents/admins/$(request.auth.uid)));
    }

    function isOwner(uid) {
      return signedIn() && request.auth.uid == uid;
    }

    // セーブデータの形と上限チェック（極端な値の書き込みを防ぐ）
    // 武器1000種の所有は weaponBits（1000bitを16進250文字）と
    // weaponLevels（Lv.2以上の武器だけ "番号:Lv" の疎な文字列）で保存する。
    // 自作技（技工房）は customSkills（最大40個のリスト。技名・文章・
    // ランク・価格・熟練Lv/EXP・使用/命中/撃破数・絵の圧縮ストローク）と
    // equippedSkills（装備中、最大2個）で保存する。技の性能はクライアントが
    // 文章と絵から再鑑定して決めるため、保存値を書き換えても威力は変わらない。
    // 自作武器（武器工房）は customWeapons（最大40個。武器名・文章・絵・
    // ランク・価格・性能・熟練Lv/EXP・使用/命中/撃破数）で保存する（v4）。
    // 絵は0..63座標の圧縮ストロークで1つ約1.8KB以下。
    // 旧形式（weaponsマップ・最大37種）と v2 形式も移行期間は受け付ける。
    // ステージは全60（unlocked<=60、stars<=60件）、ミッションは最大64件。
    // この上限変更もルールの再公開が必要。再公開前はクライアントが
    // 旧上限（18ステージ分）に収めて保存し、STAGE19以降の進行は
    // 端末バックアップに残して再公開後にクラウドへ移す。
    function validSaveCommon(s) {
      return s.get('coins', -1) is int && s.get('coins', -1) >= 0 && s.get('coins', -1) <= 99999999 &&
        s.get('gems', -1) is int && s.get('gems', -1) >= 0 && s.get('gems', -1) <= 9999999 &&
        s.get('unlocked', 0) is int && s.get('unlocked', 0) >= 1 && s.get('unlocked', 0) <= 60 &&
        s.get('best', -1) is int && s.get('best', -1) >= 0 && s.get('best', -1) <= 999999999 &&
        s.get('totalKills', -1) is int && s.get('totalKills', -1) >= 0 && s.get('totalKills', -1) <= 999999999 &&
        s.get('totalClears', -1) is int && s.get('totalClears', -1) >= 0 && s.get('totalClears', -1) <= 999999999 &&
        s.get('gachaPulls', -1) is int && s.get('gachaPulls', -1) >= 0 && s.get('gachaPulls', -1) <= 999999999 &&
        s.get('playerLevel', 0) is int && s.get('playerLevel', 0) >= 1 && s.get('playerLevel', 0) <= 99 &&
        s.get('playerXp', -1) is int && s.get('playerXp', -1) >= 0 && s.get('playerXp', -1) <= 1000000 &&
        s.get('owned', {}) is map && s.get('owned', {}).size() <= 12 &&
        s.get('stars', {}) is map && s.get('stars', {}).size() <= 60 &&
        s.get('missions', {}) is map && s.get('missions', {}).size() <= 64 &&
        s.get('equipped', '') is string && s.get('equipped', '').size() <= 32 &&
        s.get('equippedWeapon', '') is string && s.get('equippedWeapon', '').size() <= 32;
    }

    function validSaveLegacy(s) {
      return s is map &&
        s.keys().hasOnly(['coins', 'gems', 'owned', 'equipped', 'unlocked',
                          'stars', 'best', 'totalKills', 'totalClears',
                          'gachaPulls', 'playerLevel', 'playerXp',
                          'weapons', 'equippedWeapon', 'missions']) &&
        s.keys().hasAll(['coins', 'gems', 'owned', 'equipped', 'unlocked',
                         'stars', 'best', 'totalKills', 'totalClears',
                         'gachaPulls', 'playerLevel', 'playerXp',
                         'weapons', 'equippedWeapon', 'missions']) &&
        validSaveCommon(s) &&
        s.get('weapons', {}) is map && s.get('weapons', {}).size() <= 40;
    }

    function validSaveV2(s) {
      return s is map &&
        s.keys().hasOnly(['coins', 'gems', 'owned', 'equipped', 'unlocked',
                          'stars', 'best', 'totalKills', 'totalClears',
                          'gachaPulls', 'playerLevel', 'playerXp',
                          'saveVersion', 'weaponBits', 'weaponLevels',
                          'equippedWeapon', 'missions',
                          'weaponPitySSR', 'weaponPityUR', 'weaponPityNew']) &&
        s.keys().hasAll(['coins', 'gems', 'owned', 'equipped', 'unlocked',
                         'stars', 'best', 'totalKills', 'totalClears',
                         'gachaPulls', 'playerLevel', 'playerXp',
                         'saveVersion', 'weaponBits', 'weaponLevels',
                         'equippedWeapon', 'missions',
                         'weaponPitySSR', 'weaponPityUR', 'weaponPityNew']) &&
        validSaveCommon(s) &&
        s.get('saveVersion', 0) is int && s.get('saveVersion', 0) == 2 &&
        s.get('weaponBits', '') is string && s.get('weaponBits', '').size() == 250 &&
        s.get('weaponBits', '').matches('^[0-9a-f]{250}$') &&
        s.get('weaponLevels', '') is string && s.get('weaponLevels', '').size() <= 8000 &&
        s.get('weaponLevels', '').matches('^([0-9]{1,3}:[2-5](,[0-9]{1,3}:[2-5])*)?$') &&
        s.get('weaponPitySSR', -1) is int && s.get('weaponPitySSR', -1) >= 0 && s.get('weaponPitySSR', -1) <= 79 &&
        s.get('weaponPityUR', -1) is int && s.get('weaponPityUR', -1) >= 0 && s.get('weaponPityUR', -1) <= 299 &&
        s.get('weaponPityNew', -1) is int && s.get('weaponPityNew', -1) >= 0 && s.get('weaponPityNew', -1) <= 24;
    }

    function validSaveV3(s) {
      return s is map &&
        s.keys().hasOnly(['coins', 'gems', 'owned', 'equipped', 'unlocked',
                          'stars', 'best', 'totalKills', 'totalClears',
                          'gachaPulls', 'playerLevel', 'playerXp',
                          'saveVersion', 'weaponBits', 'weaponLevels',
                          'customSkills', 'equippedSkills',
                          'equippedWeapon', 'missions',
                          'weaponPitySSR', 'weaponPityUR', 'weaponPityNew']) &&
        s.keys().hasAll(['coins', 'gems', 'owned', 'equipped', 'unlocked',
                         'stars', 'best', 'totalKills', 'totalClears',
                         'gachaPulls', 'playerLevel', 'playerXp',
                         'saveVersion', 'weaponBits', 'weaponLevels',
                         'customSkills', 'equippedSkills',
                         'equippedWeapon', 'missions',
                         'weaponPitySSR', 'weaponPityUR', 'weaponPityNew']) &&
        validSaveCommon(s) &&
        s.get('saveVersion', 0) is int && s.get('saveVersion', 0) == 3 &&
        s.get('weaponBits', '') is string && s.get('weaponBits', '').size() == 250 &&
        s.get('weaponBits', '').matches('^[0-9a-f]{250}$') &&
        s.get('weaponLevels', '') is string && s.get('weaponLevels', '').size() <= 8000 &&
        s.get('weaponLevels', '').matches('^([0-9]{1,3}:[2-5](,[0-9]{1,3}:[2-5])*)?$') &&
        s.get('customSkills', []) is list && s.get('customSkills', []).size() <= 40 &&
        s.get('equippedSkills', []) is list && s.get('equippedSkills', []).size() <= 2 &&
        s.get('weaponPitySSR', -1) is int && s.get('weaponPitySSR', -1) >= 0 && s.get('weaponPitySSR', -1) <= 79 &&
        s.get('weaponPityUR', -1) is int && s.get('weaponPityUR', -1) >= 0 && s.get('weaponPityUR', -1) <= 299 &&
        s.get('weaponPityNew', -1) is int && s.get('weaponPityNew', -1) >= 0 && s.get('weaponPityNew', -1) <= 24;
    }

    function validSaveV4(s) {
      return s is map &&
        s.keys().hasOnly(['coins', 'gems', 'owned', 'equipped', 'unlocked',
                          'stars', 'best', 'totalKills', 'totalClears',
                          'gachaPulls', 'playerLevel', 'playerXp',
                          'saveVersion', 'weaponBits', 'weaponLevels',
                          'customSkills', 'equippedSkills', 'customWeapons',
                          'equippedWeapon', 'missions',
                          'weaponPitySSR', 'weaponPityUR', 'weaponPityNew']) &&
        s.keys().hasAll(['coins', 'gems', 'owned', 'equipped', 'unlocked',
                         'stars', 'best', 'totalKills', 'totalClears',
                         'gachaPulls', 'playerLevel', 'playerXp',
                         'saveVersion', 'weaponBits', 'weaponLevels',
                         'customSkills', 'equippedSkills', 'customWeapons',
                         'equippedWeapon', 'missions',
                         'weaponPitySSR', 'weaponPityUR', 'weaponPityNew']) &&
        validSaveCommon(s) &&
        s.get('saveVersion', 0) is int && s.get('saveVersion', 0) == 4 &&
        s.get('weaponBits', '') is string && s.get('weaponBits', '').size() == 250 &&
        s.get('weaponBits', '').matches('^[0-9a-f]{250}$') &&
        s.get('weaponLevels', '') is string && s.get('weaponLevels', '').size() <= 8000 &&
        s.get('weaponLevels', '').matches('^([0-9]{1,3}:[2-5](,[0-9]{1,3}:[2-5])*)?$') &&
        s.get('customSkills', []) is list && s.get('customSkills', []).size() <= 40 &&
        s.get('equippedSkills', []) is list && s.get('equippedSkills', []).size() <= 2 &&
        s.get('customWeapons', []) is list && s.get('customWeapons', []).size() <= 40 &&
        s.get('weaponPitySSR', -1) is int && s.get('weaponPitySSR', -1) >= 0 && s.get('weaponPitySSR', -1) <= 79 &&
        s.get('weaponPityUR', -1) is int && s.get('weaponPityUR', -1) >= 0 && s.get('weaponPityUR', -1) <= 299 &&
        s.get('weaponPityNew', -1) is int && s.get('weaponPityNew', -1) >= 0 && s.get('weaponPityNew', -1) <= 24;
    }

    function validSave(s) {
      return validSaveV4(s) || validSaveV3(s) || validSaveV2(s) || validSaveLegacy(s);
    }

    function validUserDoc(d) {
      return d.keys().hasOnly(['email', 'displayName', 'nameLower', 'save',
                               'banned', 'createdAt', 'updatedAt']) &&
        d.keys().hasAll(['email', 'displayName', 'nameLower', 'save', 'banned']) &&
        d.email is string && d.email.size() >= 3 && d.email.size() <= 254 &&
        d.displayName is string && d.displayName.size() <= 64 &&
        d.nameLower is string && d.nameLower.size() <= 64 &&
        d.banned is bool &&
        validSave(d.save) &&
        (!('createdAt' in d) || d.createdAt is timestamp) &&
        (!('updatedAt' in d) || d.updatedAt is timestamp);
    }

    match /users/{uid} {
      // 自分のセーブだけ読める。管理者は全員分を読める／検索できる
      allow get: if isOwner(uid) || isAdmin();
      allow list: if isAdmin();

      // 新規作成は本人のみ。BAN状態で作ることはできない
      allow create: if isOwner(uid) &&
        request.resource.data.banned == false &&
        request.resource.data.email == request.auth.token.get('email', '') &&
        validUserDoc(request.resource.data);

      // 本人は自分のセーブを更新できるが、BAN状態・作成日時は変えられない。
      // BAN中のアカウントは書き込み自体ができない。
      allow update: if isAdmin() && validUserDoc(request.resource.data)
        || (isOwner(uid) &&
            resource.data.get('banned', false) == false &&
            request.resource.data.get('banned', false) ==
              resource.data.get('banned', false) &&
            request.resource.data.get('createdAt', null) ==
              resource.data.get('createdAt', null) &&
            request.resource.data.email ==
              request.auth.token.get('email', '') &&
            validUserDoc(request.resource.data));

      allow delete: if isAdmin();
    }

    // 管理者名簿。自分の分だけ存在確認でき、書き込みは誰もできない
    // （Firebase コンソール / Admin SDK はルールをバイパスするので付与できる）
    // 本人専用フラグ exclusiveSkill: true もここにコンソールから付ける。
    match /admins/{uid} {
      allow get: if isOwner(uid) || isAdmin();
      allow list, create, update, delete: if false;
    }

    // 専用技（EX）の手動付与記録。管理画面から管理者だけが付け外しでき、
    // 対象本人と管理者だけが読める。一般ユーザーは自分に付けられない。
    function validExclusiveGrant(d) {
      return d.keys().hasOnly(['skillId', 'grantedBy', 'grantedAt']) &&
        d.keys().hasAll(['skillId', 'grantedBy']) &&
        d.skillId == 'ex-zero-realm-blackhole' &&
        d.grantedBy is string && d.grantedBy.size() <= 128 &&
        (!('grantedAt' in d) || d.grantedAt is timestamp);
    }
    match /exclusiveGrants/{uid} {
      allow get: if isOwner(uid) || isAdmin();
      allow list: if isAdmin();
      allow create, update: if isAdmin() && validExclusiveGrant(request.resource.data);
      allow delete: if isAdmin();
    }

    // お知らせ。ゲスト含め誰でも読める。投稿できるのは管理者だけ
    match /announcements/{docId} {
      allow get: if true;
      allow list: if isAdmin();
      allow create, update: if isAdmin() &&
        request.resource.data.keys().hasOnly(['text', 'updatedAt']) &&
        request.resource.data.keys().hasAll(['text']) &&
        request.resource.data.text is string &&
        request.resource.data.text.size() <= 500 &&
        (!('updatedAt' in request.resource.data) ||
         request.resource.data.updatedAt is timestamp);
      allow delete: if isAdmin();
    }

    // 上記以外はすべて拒否
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```
