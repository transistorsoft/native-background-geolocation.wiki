**Android only.** With [`app.stopOnTerminate`](https://docs.transistorsoft.com/kotlin/AppConfig/#stoponterminate) set to `false`, the SDK keeps tracking after your app's Activity is destroyed (for example, when the user swipes the app away in *Recents*). It also runs when Android starts your app's process in the background without an Activity, such as after a reboot with `app.startOnBoot = true`. When the SDK runs with no Activity, it is **headless**.

While headless, the SDK **does not** call the listeners you registered with `bgGeo.onLocation { }`, `bgGeo.onGeofence { }` and the other event methods. With [`app.enableHeadless`](https://docs.transistorsoft.com/kotlin/AppConfig/#enableheadless) set to `true`, it delivers each event to a class you write instead: your **headless task**.

You do not need a headless task to keep tracking. With `stopOnTerminate = false`, the SDK records locations, and uploads them to your `http.url` if you set one, whether or not `enableHeadless` is on. Add a headless task only when you need to run your own code in that state, for example to post a local notification or call your own service.

> **iOS has no headless task.** iOS relaunches your app in the background and your normal launch code runs, so there is nothing to register. See [`stopOnTerminate`](https://docs.transistorsoft.com/swift/AppConfig/#stoponterminate) in the Swift API reference.

## 1. Add EventBus to your app

The SDK delivers headless events through [EventBus](https://github.com/greenrobot/EventBus). `tslocationmanager` uses EventBus internally, but it declares it as a *runtime* dependency. EventBus's `@Subscribe` annotation is therefore **not** on your app's compile classpath until you add it yourself. Use the same version the SDK uses:

```kotlin
// app/build.gradle.kts
dependencies {
    // com.transistorsoft:tslocationmanager is already here (see Setup)
    implementation("org.greenrobot:eventbus:3.3.1")
}
```

```groovy
// app/build.gradle
dependencies {
    implementation 'org.greenrobot:eventbus:3.3.1'
}
```

## 2. Write the headless task

The headless task is an ordinary **public** class. It has no interface to implement, no base class and no `AndroidManifest.xml` entry. It needs only:

- a **public, no-argument constructor**. The SDK creates the instance by reflection. In Kotlin, this means a class with no constructor parameters (Kotlin classes are public by default).
- a **public method annotated `@Subscribe`** that takes one `com.transistorsoft.locationmanager.event.HeadlessEvent`.

When the SDK first needs to deliver a headless event, it creates one instance of your class and registers it with `EventBus.getDefault()`. It then posts every headless event to that instance for the life of the process.

### Kotlin

```kotlin
package com.example.myapp

import android.util.Log
import com.transistorsoft.locationmanager.event.EventName
import com.transistorsoft.locationmanager.event.HeadlessEvent
import org.greenrobot.eventbus.Subscribe
import org.greenrobot.eventbus.ThreadMode

class HeadlessTask {

    @Subscribe(threadMode = ThreadMode.MAIN)
    fun onHeadlessEvent(event: HeadlessEvent) {
        Log.d(TAG, "[onHeadlessEvent] ${event.name}")

        when (event.name) {
            EventName.TERMINATE -> {
                val config = event.terminateEvent            // JSONObject
            }
            EventName.BOOT -> {
                val config = event.bootEvent                 // JSONObject
            }
            EventName.LOCATION -> {
                val location = event.locationEvent.location  // android.location.Location
                Log.d(TAG, "[location] ${location.latitude}, ${location.longitude}")
            }
            EventName.MOTIONCHANGE -> {
                val motionChange = event.motionChangeEvent
                Log.d(TAG, "[motionchange] isMoving: ${motionChange.isMoving}")
            }
            EventName.GEOFENCE -> {
                val geofence = event.geofenceEvent
                Log.d(TAG, "[geofence] ${geofence.action} ${geofence.geofence.identifier}")
            }
            EventName.HTTP -> {
                val response = event.httpEvent
                Log.d(TAG, "[http] ${response.status}")
            }
            EventName.NOTIFICATIONACTION -> {
                val buttonId = event.notificationEvent       // String
            }
            else -> {
                val payload = event.event                    // see the table below
            }
        }
    }

    companion object {
        private const val TAG = "HeadlessTask"
    }
}
```

### Java

```java
package com.example.myapp;

import android.location.Location;
import android.util.Log;

import com.transistorsoft.locationmanager.event.EventName;
import com.transistorsoft.locationmanager.event.GeofenceEvent;
import com.transistorsoft.locationmanager.event.HeadlessEvent;
import com.transistorsoft.locationmanager.event.MotionChangeEvent;
import com.transistorsoft.locationmanager.http.HttpResponse;

import org.greenrobot.eventbus.Subscribe;
import org.greenrobot.eventbus.ThreadMode;
import org.json.JSONObject;

public class HeadlessTask {
    private static final String TAG = "HeadlessTask";

    @Subscribe(threadMode = ThreadMode.MAIN)
    public void onHeadlessEvent(HeadlessEvent event) {
        String name = event.getName();
        Log.d(TAG, "[onHeadlessEvent] " + name);

        switch (name) {
            case EventName.TERMINATE: {
                JSONObject config = event.getTerminateEvent();
                break;
            }
            case EventName.BOOT: {
                JSONObject config = event.getBootEvent();
                break;
            }
            case EventName.LOCATION: {
                Location location = event.getLocationEvent().getLocation();
                Log.d(TAG, "[location] " + location.getLatitude() + ", " + location.getLongitude());
                break;
            }
            case EventName.MOTIONCHANGE: {
                MotionChangeEvent motionChange = event.getMotionChangeEvent();
                Log.d(TAG, "[motionchange] isMoving: " + motionChange.getIsMoving());
                break;
            }
            case EventName.GEOFENCE: {
                GeofenceEvent geofence = event.getGeofenceEvent();
                Log.d(TAG, "[geofence] " + geofence.getAction() + " " + geofence.getGeofence().getIdentifier());
                break;
            }
            case EventName.HTTP: {
                HttpResponse response = event.getHttpEvent();
                Log.d(TAG, "[http] " + response.getStatus());
                break;
            }
            case EventName.NOTIFICATIONACTION: {
                String buttonId = event.getNotificationEvent();
                break;
            }
            default: {
                Object payload = event.getEvent();  // see the table below
            }
        }
    }
}
```

`ThreadMode.MAIN` runs your method on the main thread, so keep the work short. For anything that blocks, use `ThreadMode.ASYNC`, or hand the work to your own executor.

### Events and their payloads

`event.name` (`getName()`) is one of the `EventName` constants below. Read the payload with the matching getter:

| `EventName` | Getter (Java) | Kotlin property | Payload type |
|---|---|---|---|
| `TERMINATE` | `getTerminateEvent()` | `terminateEvent` | `JSONObject`: the SDK configuration |
| `BOOT` | `getBootEvent()` | `bootEvent` | `JSONObject`: the SDK configuration |
| `LOCATION` | `getLocationEvent()` | `locationEvent` | `LocationEvent` |
| `LOCATION_ERROR` | `getEvent()` | `event` | `Integer` error code (no typed getter) |
| `MOTIONCHANGE` | `getMotionChangeEvent()` | `motionChangeEvent` | `MotionChangeEvent` |
| `GEOFENCE` | `getGeofenceEvent()` | `geofenceEvent` | `GeofenceEvent` |
| `GEOFENCESCHANGE` | `getGeofencesChangeEvent()` | `geofencesChangeEvent` | `GeofencesChangeEvent` |
| `HEARTBEAT` | `getHeartbeatEvent()` | `heartbeatEvent` | `HeartbeatEvent` |
| `HTTP` | `getHttpEvent()` | `httpEvent` | `HttpResponse` |
| `ACTIVITYCHANGE` | `getActivityChangeEvent()` | `activityChangeEvent` | `ActivityChangeEvent` |
| `PROVIDERCHANGE` | `getProviderChangeEvent()` | `providerChangeEvent` | `LocationProviderChangeEvent` |
| `LOCATIONFILTER` | `getLocationFilterEvent()` | `locationFilterEvent` | `LocationFilterEvent` |
| `SCHEDULE` | `getScheduleEvent()` | `scheduleEvent` | `JSONObject`: the SDK state |
| `POWERSAVECHANGE` | `getPowerSaveChangeEvent()` | `powerSaveChangeEvent` | `PowerSaveModeChangeEvent` |
| `CONNECTIVITYCHANGE` | `getConnectivityChangeEvent()` | `connectivityChangeEvent` | `ConnectivityChangeEvent` |
| `ENABLEDCHANGE` | `getEnabledChangeEvent()` | `enabledChangeEvent` | `Boolean` |
| `NOTIFICATIONACTION` | `getNotificationEvent()` | `notificationEvent` | `String`: the button id (see [Android Custom Notification Layout](Android-Custom-Notification-Layout)) |
| `AUTHORIZATION` | `getAuthorizationEvent()` | `authorizationEvent` | `AuthorizationEvent` |

These are the SDK's Java event classes from `com.transistorsoft.locationmanager.event` (and `HttpResponse` from `com.transistorsoft.locationmanager.http`). They are not the Kotlin event classes that `bgGeo.onLocation { }` and the other listeners receive. `event.getContext()` (`event.context`) gives you a `Context`.

## 3. Configure the SDK

Turn on `enableHeadless`, keep tracking after termination with `stopOnTerminate = false`, and tell the SDK which class to create with `headlessJobService`. Taking the name from the class itself keeps it correct if you rename or move the class.

### Kotlin

```kotlin
// Within a coroutine scope, e.g. lifecycleScope.launch { } in your Activity
BGGeo.instance.ready {
    app.stopOnTerminate = false
    app.enableHeadless = true
    app.headlessJobService = HeadlessTask::class.java.name
}
```

As in the [Setup](https://docs.transistorsoft.com/kotlin/setup/) guide, call `BGGeo.init(this)` in `Application.onCreate()` and `bgGeo.setActivity(this)` in your main Activity. The SDK treats the destruction of the Activity you pass to `setActivity` as the app being terminated.

### Java

```java
TSConfig config = TSConfig.getInstance(getApplicationContext());
Editor editor = config.edit();
editor.app()
        .setStopOnTerminate(false)
        .setEnableHeadless(true)
        .setHeadlessJobService(HeadlessTask.class.getName());
editor.commit();

// `this` is your Activity: getInstance(activity) also tells the SDK which Activity to watch.
BackgroundGeolocation.getInstance(this).ready(new TSCallback() {
    @Override public void onSuccess() { }
    @Override public void onFailure(String error) { }
});
```

(`TSConfig` is `com.transistorsoft.locationmanager.config.TSConfig`, `Editor` is `com.transistorsoft.locationmanager.config.edit.Editor`, `BackgroundGeolocation` is `com.transistorsoft.locationmanager.adapter.BackgroundGeolocation` and `TSCallback` is `com.transistorsoft.locationmanager.adapter.callback.TSCallback`.)

### How the SDK finds your class

The SDK first loads the class named by `headlessJobService`. If that is empty (the default) or the class cannot be loaded, it tries one fixed fallback:

```
<package name>.BackgroundGeolocationHeadlessTask
```

`<package name>` here is `Context.getPackageName()`, which returns your **applicationId**, including any `applicationIdSuffix`. It is not your Gradle `namespace` or the package of your Activity. For example, a `debug` build type with `applicationIdSuffix = ".debug"` looks for `com.example.myapp.debug.BackgroundGeolocationHeadlessTask`. Setting `headlessJobService` from the class, as shown above, avoids this.

## 4. Keep the class in release builds (R8 / ProGuard)

The SDK creates your headless task by reflection, so nothing in your code instantiates it and R8 treats it as unused. The SDK's own consumer rules do not cover your class. Add a keep rule to your app's `proguard-rules.pro`, using your class's full name:

```proguard
-keep class com.example.myapp.HeadlessTask { *; }
```

⚠️ Without this rule, a minified release build (`isMinifyEnabled = true`) silently drops every headless event:

- A class found only through the fallback name is removed entirely.
- A class named with `HeadlessTask::class.java.name` survives only as an empty shell. In R8's default full mode, it has no constructor and no `@Subscribe` method.
- R8 also renames the class, and the new name can change from one release to the next. The SDK saves `headlessJobService` with the rest of its configuration. After an update, a headless launch that happens before your app next calls `ready()` still uses the name saved by the previous version.

## Calling the SDK from the headless task

You can call the SDK from your headless task.

**Kotlin**: `BGGeo.instance` is available as long as `BGGeo.init(this)` is in `Application.onCreate()`, which Android runs before any headless event. The Kotlin API uses `suspend` functions, so launch them from a coroutine scope your task owns:

```kotlin
package com.example.myapp

import android.util.Log
import com.transistorsoft.locationmanager.event.EventName
import com.transistorsoft.locationmanager.event.HeadlessEvent
import com.transistorsoft.locationmanager.kotlin.BGGeo
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.launch
import org.greenrobot.eventbus.Subscribe
import org.greenrobot.eventbus.ThreadMode

class HeadlessTask {
    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main)

    @Subscribe(threadMode = ThreadMode.MAIN)
    fun onHeadlessEvent(event: HeadlessEvent) {
        if (event.name == EventName.HEARTBEAT) {
            scope.launch {
                try {
                    val position = BGGeo.instance.getCurrentPosition(samples = 1, persist = false)
                    Log.d(TAG, "[getCurrentPosition] ${position.location.latitude}, ${position.location.longitude}")
                } catch (e: Exception) {
                    Log.w(TAG, "[getCurrentPosition] failed: ${e.message}")
                }
            }
        }
    }

    companion object {
        private const val TAG = "HeadlessTask"
    }
}
```

**Java**: use `BackgroundGeolocation.getInstance(event.getContext())`:

```java
case EventName.HEARTBEAT: {
    BackgroundGeolocation bgGeo = BackgroundGeolocation.getInstance(event.getContext());
    bgGeo.getCurrentPosition(new TSCurrentPositionRequest.Builder(event.getContext())
            .setSamples(1)
            .setPersist(false)
            .setCallback(new TSLocationCallback() {
                @Override public void onLocation(LocationEvent location) {
                    Log.d(TAG, "[getCurrentPosition] " + location.getLocation());
                }
                @Override public void onError(Integer code) {
                    Log.w(TAG, "[getCurrentPosition] error: " + code);
                }
            })
            .build());
    break;
}
```

(`TSCurrentPositionRequest` is `com.transistorsoft.locationmanager.location.TSCurrentPositionRequest`, `TSLocationCallback` is `com.transistorsoft.locationmanager.adapter.callback.TSLocationCallback`, and `LocationEvent` is `com.transistorsoft.locationmanager.event.LocationEvent`.)

## Testing

1. Set `logger.logLevel = LogLevel.VERBOSE` and run a debug build.
2. Watch the SDK's log: `adb logcat -s TSLocationManager`.
3. Start tracking, then swipe your app away in *Recents*.
4. Move the device, or send it locations from the emulator's *Extended controls → Location* panel.

Each event delivered to your headless task logs a line ending in:

```
🛜 💀⚡️ location
```

If something is wrong, the SDK's log says so:

| Log line | Meaning |
|---|---|
| `🛜 💀 ⏭️ skip location (enableHeadless=false)` | The app is headless but `app.enableHeadless` is `false`, so the event was dropped. |
| `HeadlessTask failed to find <class>.java ...` | Neither `headlessJobService` nor the fallback name could be loaded. Check the name, and the R8 keep rule in a release build. (The message links to the Cordova wiki; the cause is the same.) |
| `Failed to register headlessJobService: <class>: ...` | The class loaded, but EventBus rejected it: it has no public `@Subscribe` method. |
| A `NoSuchMethodException` error | The class has no public no-argument constructor. |
| An `IllegalAccessException` error | The class is not public. |
| `Attempted to post headless event <name> but there are no listeners ...` | Registration failed. One of the lines above explains why. |
