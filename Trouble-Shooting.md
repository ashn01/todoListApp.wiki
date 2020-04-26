Welcome to the todoListApp **Trouble shooting** wiki!

# Android

### Encounter yellow box with message below
`Animated: useNativeDriver was not specified. This is a required option and must be explicitly set to true or false`

#### encountered when
using Toast from native-base

#### solution
Add `useNativeDriver: true`

references: [https://reactnative.dev/blog/2017/02/14/using-native-driver-for-animated#how-do-i-use-this-in-my-app](https://reactnative.dev/blog/2017/02/14/using-native-driver-for-animated#how-do-i-use-this-in-my-app)

[https://github.com/GeekyAnts/NativeBase/issues/3109](https://github.com/GeekyAnts/NativeBase/issues/3109)

### Implementing android widget
references: [https://www.youtube.com/watch?v=xGQJg31TPtU](https://www.youtube.com/watch?v=xGQJg31TPtU)

### Updating android widget
references: [https://code.tutsplus.com/tutorials/code-a-widget-for-your-android-app-updating-your-widget--cms-30528](https://code.tutsplus.com/tutorials/code-a-widget-for-your-android-app-updating-your-widget--cms-30528)

### Usage of SQLite
#### solution
used react-native-sqlite-storage, and followed its instruction
references: [https://github.com/andpor/react-native-sqlite-storage](https://github.com/andpor/react-native-sqlite-storage)

### Push notification fired after build
push notification fires immediately with [react-native-push-notification](https://www.npmjs.com/package/react-native-push-notification)
#### solution
property of date shouldn't be past