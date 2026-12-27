# 05 — Connectivity monitor (new permission: `ACCESS_NETWORK_STATE`)

An offline-first app must know whether the device is connected. In this step we build a small `NetworkMonitor` class on top of Android's `ConnectivityManager`. It will give us two things:

- `isOnline()`: a function that answers if *right now* there is internet
- `isOnlineFlow`: a `Flow<Boolean>` that emits every time the connection appears or disappears, so the UI can show an offline banner

This is where the `ACCESS_NETWORK_STATE` permission declared in step 02 is used. Without it, `ConnectivityManager` throws a `SecurityException`.

## 5.1 What is `ConnectivityManager`?

`ConnectivityManager` is a **system service**. Android exposes hardware and system capabilities through services that you obtain with `context.getSystemService(...)`. You will use the same mechanism in step 10 to obtain the `SensorManager`.

The most useful concepts are:

- `activeNetwork`: the network the device is currently using (Wi-Fi, mobile data, ...) or `null`
- `NetworkCapabilities`: what that network can do. We check two capabilities:
  - `NET_CAPABILITY_INTERNET`: the network is supposed to reach the internet
  - `NET_CAPABILITY_VALIDATED`: Android verified that the connection really works (for example, a Wi-Fi network that requires a login page is *not* validated)
- `NetworkCallback`: a listener that Android calls when the network changes

## 5.2 Create the `OfflineException`

The repository needs a way to say *"I did not even try, because there is no connection"*. A dedicated exception type lets the ViewModel show a specific message.

Create `OfflineException.kt` in `data/network` and add the following code:

```kotlin
package com.example.recipebox.data.network

import java.io.IOException

class OfflineException : IOException("No internet connection")
```

This class extends `IOException`, so code that already handles network errors (`catch (e: IOException)`) also handles this one.

## 5.3 Create the `NetworkMonitor`

Create `NetworkMonitor.kt` in `data/network` and use this code:

```kotlin
package com.example.recipebox.data.network

import android.content.Context
import android.net.ConnectivityManager
import android.net.Network
import android.net.NetworkCapabilities
import kotlinx.coroutines.channels.awaitClose
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.callbackFlow
import kotlinx.coroutines.flow.distinctUntilChanged

class NetworkMonitor(context: Context) {

    private val connectivityManager =
        context.getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager

    fun isOnline(): Boolean {
        val network = connectivityManager.activeNetwork ?: return false
        val capabilities = connectivityManager.getNetworkCapabilities(network) ?: return false
        return capabilities.hasCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET) &&
            capabilities.hasCapability(NetworkCapabilities.NET_CAPABILITY_VALIDATED)
    }

    val isOnlineFlow: Flow<Boolean> = callbackFlow {
        val callback = object : ConnectivityManager.NetworkCallback() {
            override fun onAvailable(network: Network) {
                trySend(isOnline())
            }

            override fun onLost(network: Network) {
                trySend(isOnline())
            }

            override fun onCapabilitiesChanged(
                network: Network,
                networkCapabilities: NetworkCapabilities
            ) {
                trySend(isOnline())
            }
        }

        trySend(isOnline())
        connectivityManager.registerDefaultNetworkCallback(callback)

        awaitClose {
            connectivityManager.unregisterNetworkCallback(callback)
        }
    }.distinctUntilChanged()
}
```

## 5.4 Understand `isOnline()`

The function is a chain of checks, and each `?: return false` stops early:

1. Is there an active network? If not, it means it is offline.
2. Can we read its capabilities? If not, that means it is offline.
3. Does it claim to have internet **and** has Android validated it? If both are true, then you know you are online.

This is the function the repository will call before every network request.

## 5.5 Understand `callbackFlow`

In previous tutorials, our flows came from Room. Here we have an Android **callback** (`NetworkCallback`) and we want a **Flow**. `callbackFlow` is the bridge:

1. Inside the block we create the callback. Every time Android calls one of its methods, we call `trySend(isOnline())` to emit a new value.
2. `trySend(isOnline())` before registering sends the initial state immediately, so the UI does not have to wait for a change.
3. `registerDefaultNetworkCallback(callback)` starts listening.
4. `awaitClose { ... }` suspends until nobody collects the flow anymore, and then unregisters the callback. This avoids leaking the listener.
5. `.distinctUntilChanged()` removes repeated values (`true, true, true` becomes a single `true`), so the UI only recomposes when the state really changes.

This pattern (callback in, `trySend` on each event, `awaitClose` to clean up) works for any Android listener: sensors, location updates, Bluetooth, etc.

## 5.6 Why both a function and a flow?

- The **repository** needs a yes/no answer at a specific moment (*"should I call the API now?"*): `isOnline()`.
- The **UI** needs to react continuously (*"show the banner while offline"*): `isOnlineFlow`.

## 5.7 Build

Build the project. In the next step, the repository will use `NetworkMonitor` to decide when to synchronize.

[Previous: 04 — Network layer](04-network-layer.md) | [Next: 06 — Repository and ViewModel](06-repository-and-viewmodel.md)
