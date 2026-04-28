# LocalVision - App Mòbil Nativa amb IA Local

## Descripció
App híbrida desenvolupada amb Ionic/Vue + Capacitor que utilitza TensorFlow.js (MobileNet) per classificar imatges en temps real sense connexió a Internet.

## Estructura del Projecte
- `localvision-app/`: Codi font Vue/Ionic
- `SPEC.md`: Especificació tècnica
- `PROMPTS.md`: Informe de prompts utilitzats
- `localvision-app/android/`: Codi natiu Android (Capacitor)

## Tecnologies
- Vue.js 3 + Vite
- Ionic Framework
- Capacitor (Android)
- TensorFlow.js + MobileNet

## Instal·lació i Build
1. `npm install` (dins de localvision-app)
2. `npm run build` (genera dist/)
3. `npx cap sync` (sincronitza amb Android)
4. Configurar ANDROID_HOME i executar: `cd android && ./gradlew assembleDebug`

## Lliurables
- ✅ Codi font complet
- ✅ SPEC.md
- ✅ PROMPTS.md
- ⏳ APK (requereix Android SDK configurat)
