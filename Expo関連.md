## 初期設定

### expo-cliのインストール
```
npm install -g expo-cli
```

### expo プロジェクトの生成
```
expo init プロジェクト名
```

### expo 起動コマンド
```
expo start
```

### expoで定数を扱う


[Constants](https://docs.expo.io/versions/latest/sdk/constants/)
```
インストール
expo install expo constants
```

#### firebaseのアクセスキーなどを定数化
- app.jsonに以下の項目を追加

````
"extra": {
      "firebase": {
        "apiKey": "xxxxxxxxx",
        "authDomain": "xxxxxxxxx",
        "projectId": "sxxxxxxxxx",
        "storageBucket": "xxxxxxxxx",
        "messagingSenderId": "xxxxxxxxx",
        "appId": "1:1058416559099:web:xxxxxxxxx",
        "measurementId": "xxxxxxxxx"
      }
    }
````

- firebaseにアクセスする箇所に以下のimportを記載

````
import Constants from 'expo-constants';

if (!firebase.apps.length) {

　// Constants.manifest.extra.firebaseでapp.jsonに定義したアクセスキーなどを呼び出す
  firebase.initializeApp(Constants.manifest.extra.firebase);
}
````
### expoのアイコン
[ @expo/vector-icons@12.0.2](https://icons.expo.fyi/)

```
import { FontAwesome } from "@expo/vector-icons";

// 使用例
<FontAwesome
  style={starStyle}
  name={score >= 1 ? "star" : score >= 0.5 ? "star-half-o" : "star-o"}
/>
```

## React Native関連
### FlatList
- リスト表示
[FlatList](https://reactnative.dev/docs/flatlist)

### React Navigation
[React Navigation](https://docs.expo.io/guides/routing-and-navigation/)

[【公式】Getting started](https://reactnavigation.org/docs/getting-started/)

````
yarn add @react-navigation/native

// expo プロジェクトならinstall
expo install react-native-gesture-handler react-native-reanimated react-native-screens react-native-safe-area-context @react-native-community/masked-view
````

### StackNavigator
- 画面が上に重なるような描画を実現

[createStackNavigator](https://reactnavigation.org/docs/stack-navigator/)

````
yarn add @react-navigation/stack
````

### BottomTabNavigator
- 画面の下にタブが表示される

[createBottomTabNavigator](https://reactnavigation.org/docs/bottom-tab-navigator/)

````
yarn add @react-navigation/bottom-tabs
````

## カメラ
### ImagePicker
- [ImagePicker](https://docs.expo.io/versions/latest/sdk/imagepicker/)

````
expo install expo-image-picker

// expo-constantsもインストール
expo install expo-constants
````

````
import * as ImagePicker from "expo-image-picker";
import Constants from "expo-constants";

const getCameraRollPermission = async () => {
  // iosの時のみ実行する
  if (!!Constants.platform && Constants.platform.ios) {
    // statusに「カメラロールが許可されているか？」も情報が返ってくる
    const { status } = await ImagePicker.requestCameraPermissionsAsync();
    if (status !== "granted") {
      alert("画像を選択するためにはカメラロールの許可が必要です");
    }
  }
};

/**
 * image-pickerを起動する処理
 */
export const pickImage = async () => {
  // パーミッションの取得
  await getCameraRollPermission();
  // ImagePicker起動
  let result = await ImagePicker.launchImageLibraryAsync({
    mediaTypes: ImagePicker.MediaTypeOptions.Images,
    allowsEditing: false,
  });
  if (!result.cancelled) {
    return result.uri;
  }
  return "";
};
````

## Firebaseとの連携
[Using Firebase](https://docs.expo.io/guides/using-firebase/)

```
expo install firebase
```

[firestoreのreferenceとかsnapshotで混乱したので整理してみた](https://qiita.com/takahi5/items/a07cc77f6f11c1bd973c)

### firestore
### 複数フィールドを検索する場合、indexの設定が必要
- name == "ビスとろ" AND place == "品川"
- score > 4 AND place === '品川'
- place == '品川' ORDER BY score など
#### 単一の場合は明示的にindexが定義されるので問題ない

### indexの登録方法
- まずクエリを実行しエラーログを表示させる
```
try {
    const snapshot = await firebase
      .firestore()
      .collection("shops")
      .where("place", "==", "品川")
      .orderBy("score", "desc") // scoreの高い順にソート表示
      .get();
    const shops = snapshot.docs.map((doc) => doc.data() as Shop);
    return shops;
  } catch (err) {
    console.log(err);
    return [];
  }
```

- ターミナルにエラーログが表示されるので、そのurlに飛んでインデックスを追加する
```
The query requires an index. You can create it here:
https://console.firebase.google.com/v1/r/project/shop-review-736f1/firestore/indexes?create_composite=Ck9wcm9qZWN0cy9zaG9wLXJldmlldy03MzZmMS9kYXRhYmFzZXMvKGRlZmF1bHQpL2NvbGxlY3Rpb25Hcm91cHMvc2hvcHMvaW5kZXhlcy9fEAEaCQoFcGxhY2UQARoJCgVzY29yZRACGgwKCF9fbmFtZV9fEAI
```

### Firebase匿名認証
[JavaScript を使用して Firebase 匿名認証を行う](https://firebase.google.com/docs/auth/web/anonymous-auth?hl=ja)

### Clound Function
- アプリ側で実行できるもの(サーバーサイド)

#### できること
- FireStoreの更新時に実行
- 定期的な実行(バッチ処理)
- 外部からのhttp呼び出し(公開API)

#### 準備
- firebase CLIインストール
[Firebase CLI リファレンス](https://firebase.google.com/docs/cli)
[はじめに: 最初の関数の記述、テスト、デプロイ](https://firebase.google.com/docs/functions/get-started)


- Cloud Functionの土台準備

- Cloud Functionのデプロイ

```
// デプロイコマンド
firebase deploy --only functions

// Blazeプラン出ないと失敗する
```
#### Cloud Functionsの記載
[Cloud Firestore トリガー](https://firebase.google.com/docs/functions/firestore-events)
[バッチ書き込み](https://firebase.google.com/docs/firestore/manage-data/transactions#batched-writes)
[コレクション グループクエリ](https://firebase.google.com/docs/firestore/query-data/queries#collection-group-query)

- 型定義のsymlink (シンボリックリンク)
cloud function用のリポジトリに、ReactNativeリポジトリと連携するようにシンボリックリンクを定義する

````
ln -s [symlinkを貼る対象のパス]

例
ln -s ../../../shop-review-app/src/types 

````

シンボリックリンクを実施することで、shop-reviews-firebase/functions/src/typesにReactNativeリポジトリと同じ型定義を設定する

functions/srx/index.tsで処理を実行
- コレクショングループで対象のidのデータを一括検索
- バッチ処理(batch.updateとbatch.commit)で更新実施
※ collection group用にindexを設定する必要がある。

※cloud functionsのコードを修正したのちに、firebaseにデプロイする必要がある
```
// デプロイコマンド
firebase deploy --only functions
```

#### Cloud Firestoreのセキュリティルール
[Cloud Firestore セキュリティ ルールを使ってみる](https://firebase.google.com/docs/firestore/security/get-started?hl=ja)

##### 本番に公開する前に設定する必要あり

- Cloud Firestoireの「ルール」を変更

````
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // shopドキュメントの権限
    match /shops/{shopId} {
      // userIdがある場合、readできる
      allow read : if request.auth.uid != null;
    }
    match /shops/{shopId}/reviews/{reviewId} {
      allow read : if request.auth.uid != null;
      allow create: if request.auth.uid != null;
    }
    match /users/{userId} {
      allow read: if request.auth.uid == userId;
      allow create, update : if request.auth.uid == userId;
    }
  }
}
````

- Cloud Storageの「ルール」を変更

```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    // 全てのpathにて実行
    match /{allPaths=**} {
      // 認証されている場合、readとcreateのみ有効
      allow read, create: if request.auth != null;
    }
  }
}
```

#### 全文検索
Cloud Firestoreは検索をサポートしていない。

##### Algolia
- サードパーティのツール
  - 検索に特化したSaas
[全文検索](https://firebase.google.com/docs/firestore/solutions/search)

- algoliaのアカウント作成
https://www.algolia.com/

algoliaの設定についてはこちら
https://www.udemy.com/course/react-native-firebase/learn/lecture/21271812#questions/13571406

- API Keyなど機密情報を使用する際はこちら
[プロジェクトの環境構成を設定する](https://firebase.google.com/docs/functions/config-env)

````
// コマンドを実行 keyは各自代入
// firebaseにkeyを保存する
firebase functions:config:set algolia.id="" algolia.key=""

// 保存されたかを確認する
firebase functions:config:get

//コード上で使用する際は、functions.config()を使用する
https://firebase.google.com/docs/functions/config-env#access_environment_configuration_in_a_function

````

- algoliaの必要なライブラリをインストール

````
yarn add algoliasearch
````
