# Specify - LocalVision

## Descripció Funcional

LocalVision és una aplicació mòbil que permet als usuaris identificar objectes del món real utilitzant la càmera del dispositiu i intel·ligència artificial local. L'aplicació captura vídeo en temps real, extreu fotogrames i els processa amb un model de深度学习 pre-entrenat.

## Comportament Esperat

### Flux Principal d'Usuari

1. **Inici de l'Aplicació**
   - L'usuari obre l'aplicació
   - Veu la pantalla principal amb botons d'acció
   - L'aplicació verifica la disponibilitat de la càmera

2. **Accés a la Càmera**
   - L'usuari prem "Iniciar Càmera"
   - El sistema sol·licita permisos de càmera si cal
   - Es mostra el feed de vídeo en temps real
   - La càmera es configura en mode "environment" (càmera posterior)

3. **Inici de la Detecció**
   - L'usuari prem "Iniciar Detecció"
   - L'aplicació carrega el model MobileNet V2 (si no està carregat)
   - Es mostra un indicador de càrrega
   - S'inicia el bucle de classificació (cada 500ms)

4. **Classificació en Temps Real**
   - L'aplicació extreu un fotograma del vídeo
   - El fotograma es redimensiona a 224x224 píxels (requerit per MobileNet)
   - El model processa la imatge i retorna prediccions
   - Es mostren les 3 millors prediccions amb el seu percentatge de confiança
   - El procés es repeteix automàticament

5. **Parada**
   - L'usuari prem "Aturar"
   - Es deté el bucle de classificació
   - Es manté el feed de vídeo actiu
   - Es netegen els resultats mostrats

## Requisits Funcionals

| ID | Requisit | Prioritat |
|----|----------|-----------|
| RF1 | Accés a la càmera del dispositiu | Alta |
| RF2 | Visualització de vídeo en temps real | Alta |
| RF3 | Càrrega del model MobileNet V2 | Alta |
| RF4 | Classificació d'imatges amb IA local | Alta |
| RF5 | Mostrar les 3 millors prediccions | Alta |
| RF6 | Funcionament offline | Mitjana |
| RF7 | Interfície en català | Mitjana |
| RF8 | Indicadors de càrrega i estat | Baixa |

## Requisits No Funcionals

| ID | Requisit | Descripció |
|----|----------|------------|
| RNF1 | Rendiment | El temps de classificació ha de ser < 1 segon per imatge |
| RNF2 | Usabilitat | Interfície intuïtiva, botons grans i clars |
| RNF3 | Compatibilitat | Funcionar en Android 5.0+ (API 21+) |
| RNF4 | Privadesa | Totes les dades es processen localment, no s'envien a servidors |
| RNF5 | Mida de l'app | La mida de l'APK ha de ser raonable (< 50MB sense el model) |

## Contractes d'Interfície

### API de Càmera (getUserMedia)
```javascript
// Entrada: constraints d'àudio/vídeo
// Sortida: MediaStream amb el feed de la càmera
navigator.mediaDevices.getUserMedia({ video: { facingMode: 'environment' } })
```

### TensorFlow.js MobileNet
```javascript
// Entrada: Imatge (HTMLVideoElement o HTMLCanvasElement)
// Sortida: Array de prediccions [{className, probability}]
model.classify(imageElement)
```

## Casos d'Ús

### CU1: Classificar un objecte
**Actor:** Usuari
**Precondició:** L'aplicació està oberta, permisos de càmera concedits
**Flux principal:**
1. L'usuari prem "Iniciar Càmera"
2. L'usuari apunta la càmera a un objecte
3. L'usuari prem "Iniciar Detecció"
4. L'aplicació mostra les prediccions en temps real
5. L'usuari prem "Aturar" quan acaba

**Postcondició:** Les prediccions s'han mostrat correctament

### CU2: Ús sense connexió
**Actor:** Usuari
**Precondició:** El model MobileNet ja està emmagatzemat a la cache
**Flux principal:**
1. L'usuari activa el mode avió
2. Obre l'aplicació
3. Utilitza la classificació normalment

**Postcondició:** L'aplicació funciona sense internet

## Errors i Excepcions

| Error | Causa | Comportament esperat |
|-------|-------|---------------------|
| Càmera no disponible | Permís denegat o sense càmera | Mostrar missatge d'error amable |
| Model no carrega | Espai insuficient o error de xarxa | Reintentar o informar l'usuari |
| Classificació falla | Imatge no vàlida | Continuar amb el següent fotograma |
