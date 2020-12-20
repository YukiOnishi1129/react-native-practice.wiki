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
### Firebaseとの連携
[Using Firebase](https://docs.expo.io/guides/using-firebase/)

```
expo install firebase
```

[firestoreのreferenceとかsnapshotで混乱したので整理してみた](https://qiita.com/takahi5/items/a07cc77f6f11c1bd973c)