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
- コイン／宝石で武器ガチャ（全37種・1回100コイン）と店員ガチャ（全12人・1回150コイン）。
  武器はレアリティで火力が大きく違い、SSRは同レベルSRの約3〜4倍（戦闘力を装備画面で比較可能）。
  ダブるとレベルアップ（最大Lv.5）、Lv.5のダブりは武器40・店員60コイン返還
- ステージを遊ぶとプレイヤーレベルが上がり、称号・報酬・解放要素（Lv.3でガチャ10連）が付きます

## アカウントとセーブ
- ゲストのまま遊ぶと、この端末にローカルセーブされます
- アカウントを作成／ログインすると、コイン・武器・ステージ進行・プレイヤーレベルが
  ゲーム専用 Firebase プロジェクト `konbini-survival` の Firestore にクラウド保存され、
  別の端末でも続きから遊べます（新規アカウントにはゲストの進行が引き継がれます）
- ログイン中はゲストのローカルセーブを上書きしません。ログアウトするとゲストの続きに戻れます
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
- クライアントからは `admins` コレクションへ一切書き込めないため、
  アプリ内操作で自分を管理者にすることはできません

## セットアップ手順（Firebase 側で必要な作業）

### 現在の状態（2026-12-17 時点）
- ステージが全18個になり、ミッション受取状態（`missions`）がセーブに追加されたため、
  `validSave` の解放ステージ上限を6→18、星の上限を6→18に変更し、
  `missions`（マップ・40件まで）を許可済み（`firestore.rules`）。
  **この変更はFirebaseコンソールでルールを再公開するまで本番に反映されません。**
  未反映のままだと、STAGE 7以降の解放・クリアやミッション受取を含むクラウド保存が
  権限エラーになります（ゲストのローカルセーブは影響なし）。
  下の手順1で最新ルールを貼り直して「公開」してください。
- 武器が全37種になったため、`validSave` の武器所持上限を12→40に変更済み（同上）。
- Firebase プロジェクト `konbini-survival` 作成済み、Web アプリ登録済み
- Authentication: メール／パスワードと Google を有効化済み
- 承認済みドメインに `ryoya0320.github.io` を追加済み
- Firestore: asia-northeast1、本番環境モード
- **Firestore セキュリティルールはまだ全面拒否（`allow read, write: if false`）のままで、
  下のルールは未反映です。** この状態ではアカウント作成・ログイン自体はできても、
  クラウドセーブ・管理者判定・お知らせ取得は権限エラーになります。
  下の手順1でルールを公開するまでは、クラウド保存は完成扱いではありません。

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
    function validSave(s) {
      return s is map &&
        s.keys().hasOnly(['coins', 'gems', 'owned', 'equipped', 'unlocked',
                          'stars', 'best', 'totalKills', 'totalClears',
                          'gachaPulls', 'playerLevel', 'playerXp',
                          'weapons', 'equippedWeapon', 'missions']) &&
        s.keys().hasAll(['coins', 'gems', 'owned', 'equipped', 'unlocked',
                         'stars', 'best', 'totalKills', 'totalClears',
                         'gachaPulls', 'playerLevel', 'playerXp',
                         'weapons', 'equippedWeapon', 'missions']) &&
        s.coins is int && s.coins >= 0 && s.coins <= 99999999 &&
        s.gems is int && s.gems >= 0 && s.gems <= 9999999 &&
        s.unlocked is int && s.unlocked >= 1 && s.unlocked <= 18 &&
        s.best is int && s.best >= 0 && s.best <= 999999999 &&
        s.totalKills is int && s.totalKills >= 0 && s.totalKills <= 999999999 &&
        s.totalClears is int && s.totalClears >= 0 && s.totalClears <= 999999999 &&
        s.gachaPulls is int && s.gachaPulls >= 0 && s.gachaPulls <= 999999999 &&
        s.playerLevel is int && s.playerLevel >= 1 && s.playerLevel <= 99 &&
        s.playerXp is int && s.playerXp >= 0 && s.playerXp <= 1000000 &&
        s.owned is map && s.owned.size() <= 12 &&
        s.weapons is map && s.weapons.size() <= 40 &&
        s.stars is map && s.stars.size() <= 18 &&
        s.missions is map && s.missions.size() <= 40 &&
        s.equipped is string && s.equipped.size() <= 32 &&
        s.equippedWeapon is string && s.equippedWeapon.size() <= 32;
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
