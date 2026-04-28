# Tasks - LocalVision

## Estat Actual del Projecte

**Data:** Abril 2026  
**Versió:** 0.1.0 (Desenvolupament)

## Tasques Completades ✅

### Fase d'Inicialització
- [x] **T001** - Crear repositori local del projecte
  - Data: Setmana 1
  - Descripció: Inicialització del projecte amb Git

- [x] **T002** - Configurar projecte Vue.js + Vite
  - Data: Setmana 1
  - Comanda: `npm create vue@latest localvision-app`

- [x] **T003** - Integrar Ionic Framework
  - Data: Setmana 1
  - Paquet: `@ionic/vue`, `@ionic/vue-router`

- [x] **T004** - Configurar Capacitor per a Android
  - Data: Setmana 1
  - Comanda: `npm install @capacitor/core @capacitor/cli @capacitor/android`
  - Configurar `capacitor.config.json`

- [x] **T005** - Crear estructura base de l'aplicació
  - Data: Setmana 1
  - Fitxers: `App.vue`, `main.js`, `style.css`

### Fase de Càmera
- [x] **T006** - Implementar accés a càmera (getUserMedia)
  - Data: Setmana 1
  - Fitxer: `src/App.vue`
  - Funcionalitat: `startCamera()`

- [x] **T007** - Afegir controls de càmera
  - Data: Setmana 1
  - Botons: Iniciar Càmera, Aturar

- [x] **T008** - Configurar vídeo en temps real
  - Data: Setmana 1
  - Atributs: `autoplay`, `playsinline`, `muted`

### Fase de Documentació
- [x] **T009** - Crear README.md principal
  - Data: Setmana 2
  - Idioma: Català
  - Contingut: Descripció, instal·lació, ús

- [x] **T010** - Crear SPEC.md
  - Data: Setmana 2
  - Contingut: Especificació tècnica, flux de càmera, IA

- [x] **T011** - Crear PROMPTS.md
  - Data: Setmana 2
  - Contingut: Prompts utilitzats per a desenvolupament amb IA

- [x] **T012** - Crear foundations.md (Spec-Driven)
  - Data: Setmana 3
  - Contingut: Context, objectius, abast

- [x] **T013** - Crear specify.md (Spec-Driven)
  - Data: Setmana 3
  - Contingut: Requisits funcionals i no funcionals

- [x] **T014** - Crear planning.md (Spec-Driven)
  - Data: Setmana 3
  - Contingut: Organització, arquitectura, decisions

- [x] **T015** - Crear tasks.md (aquest fitxer)
  - Data: Setmana 3
  - Contingut: Seguiment de tasques

## Tasques en Progrés 🔄

- [ ] **T016** - Implementar càrrega del model MobileNet
  - Prioritat: Alta
  - Fitxer: `src/App.vue`
  - Funció: `loadModel()`
  - Estat: Dependències instal·lades, falta implementació

- [ ] **T017** - Connectar TensorFlow.js amb la càmera
  - Prioritat: Alta
  - Descripció: Extreure fotogrames i classificar
  - Estat: Simulació actual, falta integració real

## Tasques Pendents ⏳

### Funcionalitat Core
- [ ] **T018** - Implementar bucle de classificació (500ms)
  - Prioritat: Alta
  - Funció: `classifyFrame()`

- [ ] **T019** - Mostrar resultats de predicció
  - Prioritat: Alta
  - Mostrar: Top 3 prediccions amb percentatge

- [ ] **T020** - Afegir indicador de càrrega del model
  - Prioritat: Mitjana
  - UI: Spinner mentre carrega

### Refinament
- [ ] **T021** - Netejar codi (eliminar console.log)
  - Prioritat: Baixa
  - Fitxer: `src/App.vue`

- [ ] **T022** - Eliminar components no utilitzats
  - Prioritat: Baixa
  - Fitxer: `src/components/HelloWorld.vue`

- [ ] **T023** - Actualitzar README de localvision-app
  - Prioritat: Baixa
  - Substituir per documentació específica

### Testing
- [ ] **T024** - Provar en emulador Android
  - Prioritat: Alta
  - Prerequisit: Android Studio instal·lat

- [ ] **T025** - Provar mode offline
  - Prioritat: Alta
  - Verificar funcionament sense internet

- [ ] **T026** - Test de rendiment
  - Prioritat: Mitjana
  - Mesurar temps de classificació

### Entrega (AEA2)
- [ ] **T027** - Generar captures de pantalla
  - Prioritat: Alta
  - Estat: Pendent d'executar l'app

- [ ] **T028** - Crear document PDF d'entrega
  - Prioritat: Alta
  - Seccions: Funcionalitats, captures, procés spec-driven, annexos

- [ ] **T029** - Pujar a repositori GitHub públic
  - Prioritat: Alta
  - Crear repo, push del codi

- [ ] **T030** - Verificar accés al repositori
  - Prioritat: Alta
  - Comprovar que és públic i accessible

## Historial de Canvis

| Data | Canvi |
|------|-------|
| Abril 2026 | Creació inicial del fitxer tasks.md |
| Abril 2026 | Tasques T001-T015 marcades com a completades |

## Llegendes

- ✅ Completada
- 🔄 En progrés
- ⏳ Pendent
- ❌ Cancel·lada
