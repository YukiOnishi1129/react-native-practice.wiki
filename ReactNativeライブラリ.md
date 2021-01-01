## react-native

### FlatList
- 一覧表示する
````
<SafeAreaView style={styles.container}>
      <FlatList
        data={shops} // 配列データ
　　　　　// renderItemで、dataを展開してコンポーネントを表示
        renderItem={({ item }: { item: Shop }) => (
          <ShopReviewItem shop={item} onPress={onPressShop} />
        )}
        keyExtractor={(item, index) => index.toString()}
        numColumns={2} // 横並びに何個表示させるか？
      />
    </SafeAreaView>
````

### SafeAreaView
- スマホ上部に空間ができる

````
return (
    <SafeAreaView style={styles.container}>
      <Text>Shop Screen</Text>
    </SafeAreaView>
  );
````

### TouchableOpacity
- 囲んだものをクリックできるようにする

````
// onPressでクリック時の処理を実行
// 基本的にはnavigation.navigate('コンポーネントの名前')で、画面遷移させる

return (
    <TouchableOpacity style={styles.container} onPress={onPress}>
      <Image source={{ uri: imageUrl }} style={styles.image} />
      <Text style={styles.nameText}>{name}</Text>
      <Text style={styles.placeText}>{place}</Text>
      <Stars score={score} />
    </TouchableOpacity>
  );
````

## React Navigation
[React Navigation](https://docs.expo.io/guides/routing-and-navigation/)

[【公式】Getting started](https://reactnavigation.org/docs/getting-started/)

````
yarn add @react-navigation/native

// expo プロジェクトならinstall
expo install react-native-gesture-handler react-native-reanimated react-native-screens react-native-safe-area-context @react-native-community/masked-view
````

```
export const AppNavigator = () => {
  return (
    <NavigationContainer>
      表示させるスクリーンを囲む
      <HomeStackNavigator />
    </NavigationContainer>
  );
};
```

## StackNavigator
- 画面が上に重なるような描画を実現

[createStackNavigator](https://reactnavigation.org/docs/stack-navigator/)

````
yarn add @react-navigation/stack
````

```
// インスタンスを生成
const Stack = createStackNavigator();

export const HomeStackNavigator = () => {
  return (
    <Stack.Navigator>
     // 画面遷移するコンポーネントを囲む
      <Stack.Screen
        name="Home"
        component={HomeScreen}
        options={{ headerShown: false }}
      />
      <Stack.Screen name="Shop" component={ShopScreen} />
    </Stack.Navigator>
  );
};
```

## BottomTabNavigator
- 画面の下にタブが表示される

[createBottomTabNavigator](https://reactnavigation.org/docs/bottom-tab-navigator/)

````
yarn add @react-navigation/bottom-tabs
````

### Creating a modal stack
- モーダルの作成
[Creating a modal stack](https://reactnavigation.org/docs/modal/#creating-a-modal-stack)

## TypeScript
### 画面遷移の型情報
[Type checking with TypeScript](https://reactnavigation.org/docs/typescript/)

```
type RootStackParamList = {
  Home: undefined;
  Profile: { userId: string };
  Feed: { sort: 'latest' | 'top' } | undefined;
};
```

## push通知
[Push Notifications Overview](https://docs.expo.io/push-notifications/overview/)

- expoにターミナル上でログインする必要あり

````
expo login

```

- push通知はCloufd Functionsのスケジュール設定を使うと便利
[関数のスケジュール設定](https://firebase.google.com/docs/functions/schedule-functions)

- push通知を送付するライブラリ
[expo-server-sdk-node](https://github.com/expo/expo-server-sdk-node)