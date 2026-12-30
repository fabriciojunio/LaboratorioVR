# LaboratorioVR

*[Leia em português](README.md)*

Virtual reality chemistry lab built in Unity. A college project with gaze interaction, Google
Cardboard support and control through the phone's gyroscope.

## About

The user explores a 3D lab environment with a Cardboard headset (or just the phone screen).
Navigation and interaction happen only through gaze: looking at an object for a few moments opens an
information panel; looking at a teleport point fills the floor marker in green and moves the camera
to that spot.

## Requirements

- Unity **2022.3.62f3** (LTS). The exact version is in `ProjectSettings/ProjectVersion.txt`.
- **Android** build module installed through Unity Hub (the target is Google Cardboard).
- TextMesh Pro (already included in `Assets/TextMesh Pro/`).
- **Google Cardboard XR** plugin (see the note below).

## Google Cardboard XR dependency (important)

`Packages/manifest.json` references the Cardboard plugin through a local path on the author's
machine:

```json
"com.google.xr.cardboard": "file:C:/Users/.../cardboard-xr-plugin-1.30.1/..."
```

That path does not exist on other machines, so anyone who clones the project has to point the
dependency to wherever the plugin is. Options:

1. Download `cardboard-xr-plugin` (version 1.30.1) and change the `file:` path in
   `Packages/manifest.json` to the local folder.
2. Or install it through the Package Manager from the official repository URL
   (`https://github.com/googlevr/cardboard-xr-plugin`), using *Add package from git URL*.

Without this plugin, the project cannot resolve the XR dependencies when it opens.

## How to open

1. Open Unity Hub and add the project folder.
2. Use version **2022.3.62f3** (or the closest 2022.3 LTS available).
3. Set the Cardboard XR dependency as described above.
4. Available scenes:
   - `Assets/Scenes/SampleScene.unity` (interaction scene with the gaze scripts).
   - `Assets/3D Laboratory Environment with Appratus/Scenes/Laboratory Scene.unity`
     (the lab environment).

## Controls

- **Without gyroscope:** drag a finger on the screen to rotate the camera.
- **With gyroscope:** turn on the "Giroscópio: ON" button in the bottom right corner and move the
  device to look around.
- **Interaction:** keep the center point of the screen over an object to see its information or
  trigger the teleport.

## Android build

1. `File > Build Settings`, **Android** platform.
2. Make sure XR Plug-in Management has the Cardboard provider enabled.
3. Build the APK. Build files (`.apk`, `.aab`) are ignored by Git.

## Scripts (`Assets/Scripts/`)

- **GazeController.cs** casts a ray from the camera to detect interactive objects in the field of
  view.
- **GazeInteraction.cs** shows an information panel on screen when the user looks at an object for a
  set time.
- **TeleportPoint.cs** is a teleport point activated by gaze; it fills in green as the gaze time goes
  by and moves the camera rig to the position.
- **GyroCam.cs** controls the camera by touch or gyroscope, with a button to switch modes. It also
  creates the cursor in the center of the screen.

## Structure

```
Assets/
  Scripts/                             C# interaction scripts
  Scenes/                              interaction scene (SampleScene)
  3D Laboratory Environment.../        models, textures and lab scene package
  TextMesh Pro/                        TMP package (included)
  XR/                                  XR settings
  Plugins/Android/                     Gradle templates
Packages/                              dependency manifest
ProjectSettings/                       Unity project settings
```

## Third-party credits and licenses

- The **3D Laboratory Environment with Appratus** package
  (`Assets/3D Laboratory Environment with Appratus/`) belongs to a third party and keeps its original
  author's license. See the text in
  `Assets/3D Laboratory Environment with Appratus/Documentation/`.
- **TextMesh Pro** and the **Google Cardboard XR plugin** follow their own licenses, from Unity and
  Google.

The license of this repository (`LICENSE` file) covers only the author's original code, that is, the
scripts in `Assets/Scripts/`.

## License

Original code under the MIT license. See the `LICENSE` file.
