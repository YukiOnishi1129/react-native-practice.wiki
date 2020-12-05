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

#### エミュレーターが起動しているか確認するコマンド
```
adb devices

以下のような項目が表示されたらエミュレーターが起動している
List of devices attached
emulator-5554   device
```

#### Androidエミュレーターでアプリを起動
```
npx react-native run-android
```

### デバッグ
#### ios
- Command + Dでデバッグメニューを開く
- show inspectorをクリック
- react-devtoolsを起動
```
react-devtools &
```
- カーソルを当てた要素をreac-devtoolsで確認できる

#### android
- Command + Mでデバックメニューを開く
- Toggle Inspectorをクリック
- react-devtoolsを起動
```
react-devtools &
```
- カーソルを当てた要素をreac-devtoolsで確認できる