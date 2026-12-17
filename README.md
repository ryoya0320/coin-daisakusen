# 深夜2時のコンビニ・サバイバル

腹ペコ幽霊の大群から逃げ回る、ドラッグ移動＋自動攻撃のサバイバルゲーム。
単一HTML（`index.html`）だけで動きます。GitHub Pages: https://ryoya0320.github.io/coin-daisakusen/

## 遊び方
- ホームからステージ（全18個）を選んで出勤。制限時間まで生き残ればクリア。
  ステージごとにギミック（タイムセール／強風／雷雨／氷の床／停電・暗闇／熱々ゾーン／
  電車通過／磁気嵐／閉店アナウンス）、敵構成（魔女の遠距離攻撃・ロボ・ゾンビ等）、
  ボス技（突進・弾幕・召喚・爆発ゾーンの予告付き）が変わります。
  敵を倒すと必殺フィーバーがたまり、宝箱ではリスクと報酬のイベント選択、
  シナジーが揃うと進化カード、ホームにはミッション報酬があります
- エリアは画面よりずっと広く、カメラが追いかけます。右下にミニマップあり
- 宝石を集めてレベルアップし、強化カードを1枚選ぶ（成長はゆっくりめ）
- コイン／宝石で武器ガチャ（全1000種・1回100コイン）と店員ガチャ（全12人・1回150コイン）。
  武器は既存37種＋決定的生成963種で、内訳はLR 5／UR 15／SSR 60／SR 140／R 300／N 480。
  排出率はLR 0.1%／UR 0.4%／SSR 3%／SR 12%／R 30%／N 54.5%（10連はR以上1つ確定）。
  天井／救済はSSR以上80回・UR以上300回・新規武器25回で確定し、残り回数をガチャ画面に表示。
  武器はレアリティで火力が大きく違い、SSRは同レベルSRの約4倍、UR・LRはさらに上
  （基礎火力・攻撃間隔・範囲・射程・貫通・会心・特殊効果・エフェクト色／形状が個体ごとに違う）。
  ダブるとレベルアップ（最大Lv.5）、Lv.MAXダブりは武器がレアリティ別返還（N20〜LR1000コイン）、
  店員60コイン返還。コレクションは検索・レアリティ絞り込み・所持のみ・戦闘力順などの並び替えに対応し、
  40種ずつ段階表示する
- ステージを遊ぶとプレイヤーレベルが上がり、称号・報酬・解放要素（Lv.3でガチャ10連）が付きます

## アカウントとセーブ
- ゲストのまま遊ぶと、この端末にローカルセーブされます
- アカウントを作成／ログインすると、コイン・武器・ステージ進行・プレイヤーレベルが
  ゲーム専用 Firebase プロジェクト `konbini-survival` の Firestore にクラウド保存され、
  別の端末でも続きから遊べます（新規アカウントにはゲストの進行が引き継がれます）
- ログイン中はゲストのローカルセーブを上書きしません。ログアウトするとゲストの続きに戻れます
- 武器1000種の所有は `weaponBits`（1000bitを16進250文字）と `weaponLevels`
  （Lv.2以上の武器だけ `番号:Lv` の疎な文字列）で保存します。全1000種Lv.5でも約6KBです。
  旧形式（`weapons` マップ・最大37種）のセーブは、名前・所有・レベル・装備を引き継いで自動移行します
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
- クライアントからは `admins` コレクションへ一切書き込めないため、
  アプリ内操作で自分を管理者にすることはできません

## セットアップ手順（Firebase 側で必要な作業）

### 現在の状態（2026-12-17 時点）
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
//   （管理者付与は Firebase コンソール / Admin SDK からのみ）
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
    // 全1000種Lv.5でも約6KBで、ドキュメント上限1MiBに十分収まる。
    // 旧形式（weaponsマップ・最大37種）も移行期間は受け付ける。
    function validSaveCommon(s) {
      return s.get('coins', -1) is int && s.get('coins', -1) >= 0 && s.get('coins', -1) <= 99999999 &&
        s.get('gems', -1) is int && s.get('gems', -1) >= 0 && s.get('gems', -1) <= 9999999 &&
        s.get('unlocked', 0) is int && s.get('unlocked', 0) >= 1 && s.get('unlocked', 0) <= 18 &&
        s.get('best', -1) is int && s.get('best', -1) >= 0 && s.get('best', -1) <= 999999999 &&
        s.get('totalKills', -1) is int && s.get('totalKills', -1) >= 0 && s.get('totalKills', -1) <= 999999999 &&
        s.get('totalClears', -1) is int && s.get('totalClears', -1) >= 0 && s.get('totalClears', -1) <= 999999999 &&
        s.get('gachaPulls', -1) is int && s.get('gachaPulls', -1) >= 0 && s.get('gachaPulls', -1) <= 999999999 &&
        s.get('playerLevel', 0) is int && s.get('playerLevel', 0) >= 1 && s.get('playerLevel', 0) <= 99 &&
        s.get('playerXp', -1) is int && s.get('playerXp', -1) >= 0 && s.get('playerXp', -1) <= 1000000 &&
        s.get('owned', {}) is map && s.get('owned', {}).size() <= 12 &&
        s.get('stars', {}) is map && s.get('stars', {}).size() <= 18 &&
        s.get('missions', {}) is map && s.get('missions', {}).size() <= 40 &&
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

    function validSave(s) {
      return validSaveV2(s) || validSaveLegacy(s);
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
    match /admins/{uid} {
      allow get: if isOwner(uid) || isAdmin();
      allow list, create, update, delete: if false;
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
