# 深夜2時のコンビニ・サバイバル

腹ペコ幽霊の大群から逃げ回る、ドラッグ移動＋自動攻撃のサバイバルゲーム。
単一HTML（`index.html`）だけで動きます。GitHub Pages: https://ryoya0320.github.io/coin-daisakusen/

## 遊び方
- ホームからステージ（全6つ）を選んで出勤。制限時間まで生き残ればクリア
- エリアは画面よりずっと広く、カメラが追いかけます。右下にミニマップあり
- 宝石を集めてレベルアップし、強化カードを1枚選ぶ（成長はゆっくりめ）
- コイン／宝石で武器ガチャ。闇を裂く黒曜の魔剣、終焉を告げる深紅の鎌など全12種
- ステージを遊ぶとプレイヤーレベルが上がり、称号・報酬・解放要素（Lv.3でガチャ10連）が付きます

## アカウントとセーブ
- 未接続の間はゲストとしてこの端末にローカルセーブされます
- アカウント作成・ログイン・クラウドセーブを使うには、このゲーム専用の
  Firebaseプロジェクトを作り、`index.html` の `FIREBASE_CONFIG` にウェブ設定を入れてください
  （Firebase Authentication のメール／パスワードとGoogleを有効化、Firestoreを作成）
- パスワードは Firebase Auth が管理し、アプリ側では保存しません

## 管理者画面
- 管理者はこのゲーム専用の管理者アカウントのみ。一般ユーザーの登録では管理者になれません
- 管理者判定は Firebase Auth のカスタムクレーム `admin: true`、または
  Firestore の `admins/{uid}` ドキュメントの存在で行います（付与はコンソール／Admin SDKから）
- 管理者でログインした時だけホームに「管理」タブが出て、ユーザー検索・コイン／宝石付与・
  ステージ解放・セーブリセット・BAN／解除・お知らせ・ガチャ確率確認ができます

## Firestore セキュリティルール例
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isAdmin() {
      return request.auth != null &&
        (request.auth.token.admin == true ||
         exists(/databases/$(database)/documents/admins/$(request.auth.uid)));
    }
    match /users/{uid} {
      allow read: if request.auth != null && (request.auth.uid == uid || isAdmin());
      allow create: if request.auth != null && request.auth.uid == uid;
      allow update: if isAdmin() ||
        (request.auth != null && request.auth.uid == uid &&
         !request.resource.data.diff(resource.data).affectedKeys().hasAny(['banned']));
      allow delete: if isAdmin();
    }
    match /admins/{uid} {
      allow read: if request.auth != null && request.auth.uid == uid;
      allow write: if false;
    }
    match /announcements/{doc} {
      allow read: if true;
      allow write: if isAdmin();
    }
  }
}
```
