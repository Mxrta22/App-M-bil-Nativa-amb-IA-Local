# PROMPTS.md - Informe de Prompts

## Model TensorFlow escollit
MobileNet V2 (17MB quantized) - Model de classificació d'imatges pre-entrenat amb 1000 classes.

## Prompts utilitzats

### 1. Inicialització del projecte
"Create Ionic Vue project with Capacitor for mobile app development"

### 2. Integració TensorFlow.js amb Vue
"Set up TensorFlow.js MobileNet model in Vue component with video feed from camera"

### 3. Implementació de la càmera
"Implement camera access using HTML5 getUserMedia API in Vue"

### 4. Classificació en temps real
"Add classifyFrame function to run MobileNet inference on video element"

### 5. Build Android
"Configure Capacitor for Android build and sync project"

## Pantalles de l'app
1. Pantalla principal amb vídeo de la càmera
2. Botó per iniciar càmera
3. Botó per analitzar frame
4. Mostra top 3 prediccions amb percentatge de confiança
5. Indicador de càrrega mentre es carrega el model
