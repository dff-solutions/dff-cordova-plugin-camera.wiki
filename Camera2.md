# Camera2
<!-- TOC depthFrom:2 -->

- [Technische Anforderungen](#technische-anforderungen)
- [Ablauf der App](#ablauf-der-app)
    - [Genereller Ablauf](#genereller-ablauf)
    - [CameraActivity](#cameraactivity)
    - [Orientation](#orientation)
- [Dagger](#dagger)
- [Links](#links)

<!-- /TOC -->

## Technische Anforderungen
- [x] Android
  - [x] `>= 5.0`

## Ablauf der App
Die folgenden Diagramme veranschaulichen den Ablauf vom `Camera Plugin`.

### Genereller Ablauf
![](https://github.com/dff-solutions/dff-cordova-plugin-camera/wiki/assets/GeneralSequence.svg)
1. Der Webview ruft die Action takePhoto auf.  
2. Der ActionsManager erstellt die Action und führt sie aus.
3. Die Action takePhotot startet per Intent die Camera Activty
4. Wird ein Foto gemacht, wird es im ImageHelper als Base64 String gespeichert.
5. Falls `withPreview` gesetzt ist, wird die PreviewAcitivty gestartet.
6. Wird einer der Buttons auf der PreviewActivity gedrückt, wird die Acitivty geschlossen und das `Result` zurück gegeben. Bei `Result = ok` wird das Foto zurück gegeben. Bei `Result = repeat` wird die CameraActivity wieder gestaret. Bei `Result = canceled` wird die CameraActivity beendet ohne ein Bild zurück zu geben. 
7. Das Foto wird als Base64 String per `CallbackContext` zum Webview zurück gegeben.

### CameraActivity
Die Grafik zeigt einen detailierteren Ablauf der `CameraAcitivty`. 
![](https://github.com/dff-solutions/dff-cordova-plugin-camera/wiki/assets/CameraFlowchart.svg)


### Orientation
In Android ist die Orientierung invertiert. Sprich 90 Grad entsprechen 270 und umgekehrt. Das nachfolgende Diagramm zeigt wie das `Camera Plugin` die aktuelle Rotation bestimmt.

![](https://github.com/dff-solutions/dff-cordova-plugin-camera/wiki/assets/Orientation.svg)

## Dagger
![](https://github.com/dff-solutions/dff-cordova-plugin-camera/wiki/assets/DaggerComponets.svg)

## Links
- [Camera2 API](https://developer.android.com/reference/android/hardware/camera2/package-summary)
- [Camera versioning](https://source.android.com/devices/camera/versioning)
- [Dagger2 for Android Beginners](https://medium.com/@harivigneshjayapalan/dagger-2-for-android-beginners-introduction-be6580cb3edb)