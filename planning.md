# Planning - LocalVision

## Organització de Tasques

### Fase 1: Inicialització i Configuració (Completada)
- [x] Crear projecte Vue.js amb Vite
- [x] Integrar Ionic Framework per a UI
- [x] Configurar Capacitor per a entorn natiu
- [x] Configurar Android platform
- [x] Crear estructura base de l'aplicació

### Fase 2: Implementació de la Càmera (Completada)
- [x] Implementar accés a càmera amb getUserMedia
- [x] Configurar vídeo en temps real
- [x] Afegir botons de control (Iniciar/Aturar)
- [x] Gestionar permisos de càmera

### Fase 3: Integració de TensorFlow.js (En progrés)
- [x] Instal·lar dependències (tensorflow.js, mobilenet)
- [ ] Carregar model MobileNet V2
- [ ] Implementar classificació d'imatges
- [ ] Extreure fotogrames del vídeo
- [ ] Mostrar resultats de predicció

### Fase 4: Refinament i Testing (Pendent)
- [ ] Provar en dispositiu físic Android
- [ ] Optimitzar rendiment
- [ ] Millorar gestió d'errors
- [ ] Netejar codi (eliminar console.log)

### Fase 5: Documentació i Entrega (En progrés)
- [x] Crear README.md
- [x] Crear SPEC.md
- [x] Crear PROMPTS.md
- [x] Crear foundations.md
- [x] Crear specify.md
- [x] Crear planning.md
- [x] Crear tasks.md
- [ ] Generar captures de pantalla
- [ ] Crear document PDF d'entrega
- [ ] Pujar a repositori GitHub públic

## Estructura Tècnica

### Arquitectura de l'Aplicació

```
┌─────────────────────────────────────┐
│         Interfície (Vue + Ionic)    │
│  ┌──────────────────────────────┐   │
│  │  App.vue (Lògica principal)  │   │
│  └──────────────────────────────┘   │
└──────────────┬──────────────────────┘
               │
       ┌───────┴───────┐
       │               │
┌──────▼──────┐ ┌─────▼──────────┐
│  Càmera     │ │  TensorFlow.js │
│ (getUserMedia)│ │  (MobileNet)  │
└─────────────┘ └────────────────┘
               │
       ┌───────┴───────┐
       │   Capacitor   │
       │  (Android)    │
       └───────────────┘
```

### Tecnologies Seleccionades

| Tecnologia | Versió | Justificació |
|------------|--------|--------------|
| Vue.js | 3.5.x | Framework reactiu, fàcil d'aprendre |
| Vite | 8.0.x | Bundler ràpid, hot reload |
| Ionic | 8.8.x | Components UI natius per a mòbil |
| Capacitor | 8.3.x | Pont per a funcionalitats natives |
| TensorFlow.js | 4.22.x | IA en el navegador |
| MobileNet | 2.1.x | Model lleuger i eficient |

### Decisions Tècniques

1. **Per què Vue.js i no React?**
   - Simplícit i menor corba d'aprenentatge
   - Integració bona amb Ionic

2. **Per què TensorFlow.js i no un model natiu?**
   - Permet usar tecnologies web
   - Fàcil prototipat
   - Més accessible per a desenvolupadors web

3. **Per què MobileNet V2?**
   - Model optimitzat per a dispositius mòbils
   - Mida reduïda (~17MB)
   - Bona precisió per a 1000 categories comunes

4. **Per què Capacitor i no Cordova?**
   - Més modern i millor mantingut
   - Millor rendiment
   - Suport oficial d'Ionic

## Pla de Testing

### Testing Manual
1. Provar accés a càmera en diferents dispositius
2. Verificar classificació amb objectes comuns (tauletes, ampolles, etc.)
3. Provar mode offline (desconnectar internet)
4. Verificar permisos de càmera

### Dispositius de Prova
- [ ] Emulador Android (Android Studio)
- [ ] Dispositiu físic (si està disponible)

## Mètriques d'Èxit

| Mètrica | Objectiu | Mesura |
|---------|----------|--------|
| Temps de càrrega inicial | < 3 segons | Cronòmetre |
| Temps de classificació | < 1 segon | Console.time |
| Precisió | > 70% | Proves amb objectes coneguts |
| Mida APK | < 50MB | Android Studio |

## Riscos i Mitigació

| Risc | Probabilitat | Impacte | Mitigació |
|------|--------------|---------|-----------|
| Model no carrega | Mitjana | Alt | Emmagatzemar a cache, reintentar |
| Rendiment lent | Alta | Mitjana | Optimitzar mida d'imatge, throttling |
| Problemes de càmera | Baixa | Alt | Fallback a mode simulació |
| Capacitor no sincronitza | Baixa | Mitjana | Seguiir documentació oficial |

## Cronograma

| Setmana | Tasca |
|---------|-------|
| 1 | Setup inicial i càmera |
| 2 | Integració TensorFlow |
| 3 | Testing i documentació |
| 4 | Entrega final |
