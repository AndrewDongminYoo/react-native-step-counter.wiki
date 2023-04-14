# Convert Async Method to Sync

## 🐰 dongmin,yu

We are making a cross-platform native module for React Native native applications, and we plan to set the interface well in JavaScript bridge code and implement it in native code. But the team leader who ordered this project wants all the major methods to be synchronized. If I ask the device user for motion tracking permission, does the function for the permission request only request, but don’t care what is returned, and does the module user check whether the permission is granted separately without a callback function? I don't know how to transfer a method that has to be asynchronous into a complete synchronous method.

## 🤖 ChatGPT Davinci

It is not recommended to make asynchronous methods synchronous as it can lead to poor performance and potentially cause the application to freeze or crash. Instead, you should provide a callback function to handle the result of the permission request and allow the module user to check whether the permission has been granted. This is the standard way of handling asynchronous operations in React Native and is in line with the expected behavior of native modules in this environment.

## 🐰 dongmin,yu

Now, I'm going to write a JavaScript bridge for React Native. The main methods are not expressions that have a callback function as a parameter, but rather as a perfectly asynchronous function, or if possible, convert it into a synchronous function. The main functions are "request permission from the user in motion", "query permission to the app where the module is installed" and asynchronous Enum value. Depending on the hardware/software version of the target device, certain features are not supported, or the user is so sensitive that cannot agree permission, so we write defense codes against it, but they never stop the main app itself because it is only an imposed function of the app. Write the index.ts of this module in the simplest possible structure and show it to me. In the end, the only integration of all the functions you want to implement is to implement the "pedometer" feature. There's no need to be complicated.

## 🤖 ChatGPT Davinci

Here is an example of the JavaScript bridge code for the cross-platform native module in TypeScript:

```typescript
import { NativeModules, NativeEventEmitter } from 'react-native';

const { PedometerModule } = NativeModules;

const pedometerEventEmitter = new NativeEventEmitter(PedometerModule);

export enum PermissionStatus {
  GRANTED = 'granted',
  DENIED = 'denied',
  UNDETERMINED = 'undetermined',
}

export async function requestMotionTrackingPermission() {
  return PedometerModule.requestMotionTrackingPermission();
}

export async function queryMotionTrackingPermission() {
  return PedometerModule.queryMotionTrackingPermission();
}

export function startPedometerUpdates() {
  PedometerModule.startPedometerUpdates();
  return pedometerEventEmitter.addListener('PedometerData', pedometerData => {
    console.log('Pedometer data:', pedometerData);
  });
}

export function stopPedometerUpdates(listener) {
  listener.remove();
  PedometerModule.stopPedometerUpdates();
}
```

This code uses the `NativeModules` and `NativeEventEmitter` objects from the React Native API to access the native module and create an event emitter. The module exports several functions that interact with the native module and allow the module user to request and query motion tracking permission, start and stop pedometer updates, and handle the received pedometer data.

Note that the motion tracking permission request and the query functions are asynchronous and return a promise that resolves to the permission status. This is the recommended way to handle permission requests in React Native. The pedometer updates use an event emitter to listen for updates and log the received data, but you can modify this code to handle the data as needed.

## 🐰 dongmin,yu

Good. Then I think we should embed the example code for developers using this module into the document, can you make it?

## 🤖 ChatGPT Davinci

Sure! Here is an example of how a developer might use the cross-platform native module in their React Native app:

```typescript
import React, { useState, useEffect } from 'react';
import { View, Text, Button } from 'react-native';
import { requestMotionTrackingPermission, queryMotionTrackingPermission, startPedometerUpdates, stopPedometerUpdates, PermissionStatus } from './PedometerModule';

const App = () => {
  const [permissionStatus, setPermissionStatus] = useState(PermissionStatus.UNDETERMINED);
  const [pedometerListener, setPedometerListener] = useState(null);

  useEffect(() => {
    queryMotionTrackingPermission()
      .then(status => setPermissionStatus(status))
      .catch(error => console.error(error));
  }, []);

  const requestPermission = async () => {
    try {
      const status = await requestMotionTrackingPermission();
      setPermissionStatus(status);
    } catch (error) {
      console.error(error);
    }
  };

  const startUpdates = () => {
    setPedometerListener(startPedometerUpdates());
  };

  const stopUpdates = () => {
    stopPedometerUpdates(pedometerListener);
    setPedometerListener(null);
  };

  return (
    <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
      <Text>Motion Tracking Permission: {permissionStatus}</Text>
      {permissionStatus === PermissionStatus.UNDETERMINED ? (
        <Button title="Request Permission" onPress={requestPermission} />
      ) : null}
      {permissionStatus === PermissionStatus.GRANTED ? (
        <>
          <Button title="Start Pedometer Updates" onPress={startUpdates} />
          <Button title="Stop Pedometer Updates" onPress={stopUpdates} />
        </>
      ) : null}
    </View>
  );
};

export default App;
```

In this example, the app uses the `useState` and `useEffect` hooks to manage the motion tracking permission status and the pedometer updates. The `queryMotionTrackingPermission` function is called on component mount to retrieve the current permission status. The `requestMotionTrackingPermission` function can be called to request permission from the user, and the `startPedometerUpdates` and `stopPedometerUpdates` functions are used to start and stop pedometer updates. The received data can be logged or processed as needed.

This is just one example of how the module can be used, and the actual implementation may vary depending on the requirements of your app.

## 🐰 dongmin,yu

Sounds like a good example code. Can you compile the example into a react class component and show it again?

## 🤖 ChatGPT Davinci

Sure, here is an example of the same functionality using a React class component:

```typescript
import React, { Component } from 'react';
import { View, Text, Button } from 'react-native';
import { requestMotionTrackingPermission, queryMotionTrackingPermission, startPedometerUpdates, stopPedometerUpdates, PermissionStatus } from './PedometerModule';

class App extends Component {
  state = {
    permissionStatus: PermissionStatus.UNDETERMINED,
    pedometerListener: null,
  };

  componentDidMount() {
    queryMotionTrackingPermission()
      .then(status => this.setState({ permissionStatus: status }))
      .catch(error => console.error(error));
  }

  requestPermission = async () => {
    try {
      const status = await requestMotionTrackingPermission();
      this.setState({ permissionStatus: status });
    } catch (error) {
      console.error(error);
    }
  };

  startUpdates = () => {
    const pedometerListener = startPedometerUpdates();
    this.setState({ pedometerListener });
  };

  stopUpdates = () => {
    stopPedometerUpdates(this.state.pedometerListener);
    this.setState({ pedometerListener: null });
  };

  render() {
    const { permissionStatus, pedometerListener } = this.state;

    return (
      <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
        <Text>Motion Tracking Permission: {permissionStatus}</Text>
        {permissionStatus === PermissionStatus.UNDETERMINED ? (
          <Button title="Request Permission" onPress={this.requestPermission} />
        ) : null}
        {permissionStatus === PermissionStatus.GRANTED ? (
          <>
            <Button title="Start Pedometer Updates" onPress={this.startUpdates} />
            <Button title="Stop Pedometer Updates" onPress={this.stopUpdates} />
          </>
        ) : null}
      </View>
    );
  }
}

export default App;
```

In this example, the component uses the `state` property to manage the motion tracking permission status and the pedometer updates, and the `componentDidMount` lifecycle method to retrieve the current permission status on component mount. The rest of the functionality is similar to the functional component example.

[related commit: NativeStepCounterSpec.java](https://github.com/AndrewDongminYoo/react-native-step-counter/blob/1a542e420edfaf6f736c772e14587fe4bef695b3/android/build/generated/source/codegen/java/com/stepcounter/NativeStepCounterSpec.java)