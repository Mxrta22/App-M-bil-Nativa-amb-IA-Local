# SPEC.md - App Mòbil Nativa amb IA Local
## App Name: LocalVision - Classificació d'Imatges en Temps Real
## Model TensorFlow.js: MobileNet V2
- Pes: ~17MB (quantized version)
- Tipus: Classificació d'imatges pre-entrenat (1000 classes comunes)
## Flux de Càmera
1. Sol·licitar permís de càmera via Capacitor Camera
2. Capturar flux de vídeo en temps real (HTML5 Video Element)
3. Extreure frames cada 500ms per evitar sobrecàrrega
4. Passar frame a TensorFlow.js per inferència
## Feedback a l'Usuari
- Mostrar top 3 prediccions amb percentatge de confiança
- Indicador de "Processant..." mentre es carrega el model
- Vídeo de la càmera en pantalla completa amb overlay de resultats
