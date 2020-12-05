### プロジェクト作成
- TypeScript環境
```
npx react-native init MyApp --template react-native-template-typescript
```

### ローカル環境起動(iOS)
#### native層の依存パッケージのインストール
```
cd ios
pod install --repo-update
```

#### iosシミュレーターでアプリを起動
```
※プロジェクト直下でコマンド実行
npx react-native run-ios
``` 

### ローカル環境起動(android)
- Androidエミュレーターを立ち上げてからコマンド実行
```
npx react-native run-android
```