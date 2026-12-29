# GLB 3D Viewer

Android app for opening local .glb/.gltf models. Arabic-first interface, Android document picker, touch orbit/zoom/pan controls.

## Build
GitHub Actions builds a debug APK on every push to main. Download the artifact named **GLB-3D-Viewer-debug-apk** from the workflow run.

## Runtime requirement
The Google model-viewer rendering engine is loaded from its official CDN, so an internet connection is required to load the viewer engine. The model file is selected from local storage. This is a debug APK, not a Play Store-signed release.
