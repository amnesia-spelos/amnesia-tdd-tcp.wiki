## Side-Apps

Side-apps are a feature introduced in amnesia-tdd-tcp `v.0.0.2` allowing users and developers to provide a relative path to an executable that is supposed to be running along with the game, while defining basic behavior in case of the application exiting while the game is still running.

### Definition file

To register a new side-app, create or modify the `side-apps.xml` file in the same directory as `Amnesia.exe`.

```
Amnesia The Dark Descent/
├── Amnesia.exe
└── side-apps.xml
```

The contents of `side-apps.xml` should respect the following structure:

```xml
<AmnesiaSideApps>
  <App CrashBehavior="Restart">./streamnesia/Streamnesia.exe</App>
  <App CrashBehavior="CrashGame">./TestApp_1.exe</App>
  <App CrashBehavior="Ignore">./TestApp_2.exe</App>
</AmnesiaSideApps>
```

- The `<AmnesiaSideApps>` elements should contain an `<App>` element for each application you want to run along with the main game.
- The `CrashBehavior` attribute of the `<App>` element can be one of three values: `Ignore` (used if missing), `CrashGame`, or `Restart`.
- The text content of the `<App>` element must be a relative (or absolute) path to the target executable of the side-app.

### CrashBehavior

The crash behavior tells Amnesia what to do in case the side-app closes, for example due to an internal error.

- `Ignore`: The game does nothing, the side-app is left closed.
- `Restart`: The game immediately starts the side-app again. (⚠️ this can potentially lead to a start-up/cash loop if the side-app immediately exits)
- `CrashGame`: The game crashes with a message stating the side-app closed unexpectedly.

### Usage / Purpose

This feature is mainly intended for side-app developers integrating with amnesia-tdd-tcp using our [custom protocol](https://github.com/amnesia-spelos/amnesia-tdd-tcp/wiki/Custom-Protocol).

For example, if an `Amnesia-Multiplayer-Client.exe` application connects to the game to provide multiplayer functionality, it could be registered as a side-app. That way, when a user launches their `Amnesia.exe` the multiplayer client also runs, ensuring it closes along with the game.
