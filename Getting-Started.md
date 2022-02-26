# Getting Started
This wiki page will guide you through all the steps involved in communicating with Discord via KDiscordIPC.

Remember, KDiscordIPC attempts to implement all of the features that Discord's [GameSDK](https://discord.com/developers/docs/game-sdk/sdk-starter-guide) has, so if you have experience with that, this should be a piece of cake for you! 🍰 

### Create an application on Discord's Developer Portal
1. Go to https://discord.com/developers/applications

2. Create a new application
  <img width="420" alt="image" src="https://user-images.githubusercontent.com/71222289/155856406-9590a724-0113-41a0-901b-1bef6a23a2b5.png">

3. Name your application, this is what people will see on your profile. (Playing **My Awesome Application**)
  <img width="310" alt="image" src="https://user-images.githubusercontent.com/71222289/155856418-5be74482-7dfb-4cff-aa61-e7d78b876b41.png">

4. Configure your application however you'd like, once you're finished, copy your "Application ID"
  <img width="420" alt="image" src="https://user-images.githubusercontent.com/71222289/155856491-db19a2c2-93f7-4702-8013-7bdc0242c089.png">

### Connecting to the Discord Client with KDiscordIPC

**Note:** This section assumes that you already have KDiscordIPC installed in your project, if you haven't, check out the [README](https://github.com/cbyrneee/KDiscordIPC#readme)!

To get KDiscordIPC working, the first thing you need to do is instantiate it:
```kotlin
suspend fun main() {
    val ipc = KDiscordIPC("YOUR_CLIENT_ID")
    ipc.connect()
}
```

If you run this code now, it may appear like nothing's happening, that's because we're not listening to any events!

Let's change that, the most important event when communicating with Discord is the ``READY`` event. The ``READY`` event is sent to us by Discord once it has confirmed that everything is OK with our connection. (Our client ID is valid, etc.)

```kotlin
suspend fun main() {
    val ipc = KDiscordIPC("YOUR_CLIENT_ID")
    ipc.on<ReadyEvent> {
        println("Yay, we have connected to Discord! The user is: ${data.user}")
    }
    ipc.connect()
}
```

If you run this code now, you should see that KDiscordIPC has successfully managed to connect with Discord, and Discord has sent us the ``READY`` event.

Let's also listen to the ``ERROR`` event so we know when something goes wrong.

```kotlin
suspend fun main() {
    val ipc = KDiscordIPC("YOUR_CLIENT_ID")
    ipc.on<ReadyEvent> {
        println("Yay, we have connected to Discord! The user is: ${data.user}")
    }

    ipc.on<ErrorEvent> {
        System.err.println("Oh noes, an error occurred (${data.code}): ${data.message}")
    }

    ipc.connect()
}
```

### Set the user's activity (a.k.a. rich presence) with KDiscordIPC

Now that we've started listening to some events (``READY`` and ``ERROR``), let's try setting our user's activity. Luckily, with KDiscordIPC, this process is extremely simple!

All we need to do is set our presence once we receive the ``READY`` event! (You can do this at any point an time, as long as it is **after** we receive the ``READY`` event)

```kotlin
suspend fun main() {
    val ipc = KDiscordIPC("YOUR_CLIENT_ID")
    ipc.on<ReadyEvent> {
        println("Yay, we have connected to Discord! The user is: ${data.user}")
        
        ipc.activityManager.setActivity("My game", "Singleplayer") {
            // You can do stuff like add buttons, add images, set timestamps, etc.
            button("Get KDiscordIPC", "https://github.com/cbyrneee/KDiscordIPC")
        }
    }
    
    ...
```

If you run this code, you should be able to see your presence on your profile! :tada:

<img width="314" alt="image" src="https://user-images.githubusercontent.com/71222289/155856897-918407fb-2aec-4c41-9746-185246e66a88.png">

