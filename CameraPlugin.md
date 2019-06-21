# CameraPlugin

<!-- TOC depthFrom:2 -->

- [Ablauf der App](#ablauf-der-app)
    - [Genereller Ablauf](#genereller-ablauf)
    - [CameraActivity](#cameraactivity)
    - [Orientation](#orientation)
- [Dagger](#dagger)
- [CallbackContext](#callbackcontext)

<!-- /TOC -->

## Ablauf der App

Die folgenden Diagramme veranschaulichen den Ablauf vom `Camera Plugin`.

### Genereller Ablauf

![](https://github.com/dff-solutions/dff-cordova-plugin-camera/wiki/assets/GeneralSequence.svg)
1. Der Webview ruft die Action takePhoto auf.  
2. Der ActionsManager erstellt die Action und führt sie aus.
3. Die Action takePhotot startet per Intent die Camera Activty
4. Wird ein Foto gemacht, wird es im ImageHelper als Base64 String gespeichert.
5. Falls `withPreview` gesetzt ist, wird die PreviewAcitivty gestartet. Ansonsten gehe zu 7.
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


## CallbackContext

Die CallbackContexte werden alle in einer Liste im `CallbackContextHelper` gespeichert. Tritt ein Fehler auf oder wird ein Bild zurück gegeben, wird an alle gespeicherten CallbackContexte das Bild bzw. der Fehler zurück geben.   
