# Foundations - LocalVision

## Context

L'aplicació **LocalVision** neix de la necessitat de demostrar el potencial de la IA local en dispositius mòbils. Actualment, la majoria d'aplicacions de visió artificial depenen de serveis cloud, el que implica latència, dependència de connexió i preocupacions de privadesa.

LocalVision proposa un enfocament alternatiu: portar la intel·ligència artificial directament al dispositiu de l'usuari, utilitzant tecnologies web modernes empaquetades com a aplicació nativa.

## Objectius

### Objectiu General
Desenvolupar una aplicació mòbil nativa que realitzi classificació d'imatges en temps real utilitzant IA local (TensorFlow.js) sense necessitat de connexió a internet.

### Objectius Específics
1. Implementar un sistema de visió artificial que funcioni 100% offline
2. Utilitzar tecnologies web (Vue.js + Ionic) empaquetades amb Capacitor per a entorn natiu
3. Integrar el model MobileNet V2 per classificació d'imatges
4. Proporcionar una interfície d'usuari intuïtiva i responsive
5. Documentar tot el procés amb metodologia Spec-Driven Development

## Abast (Scope)

### Inclòs en el Projecte
- Aplicació mòbil per a Android (via Capacitor)
- Accés a càmera en temps real
- Classificació d'imatges amb MobileNet V2 (1000 categories)
- Interfície en català
- Funcionament offline complet (un cop descarregat el model)
- Documentació completa (README, SPEC, PROMPTS)

### Exclòs del Projecte
- Suport per a iOS (limitació de temps)
- Entrenament de models personalitzats
- Emmagatzematge d'historial de deteccions
- Compartició de resultats a xarxes socials
- Mode fosc (dark mode)
- Suport per a múltiples idiomes

## Stakeholders

| Rol | Descripció |
|-----|-----------|
| Desenvolupador | Estudiant responsable del desenvolupament |
| Professorat | Avaluadors del projecte AEA2 |
| Usuaris finals | Usuaris que vulguin classificar objectes offline |

## Restriccions i Limitacions

1. **Tècniques:**
   - El model MobileNet V2 pesa ~17MB (cal descarregar-lo la primera vegada)
   - Rendiment limitat per la capacitat de processament del dispositiu
   - TensorFlow.js és més lent que TensorFlow natiu

2. **Temporals:**
   - Projecte desenvolupat dins el marc temporal del mòdul formatiu

3. **Plataforma:**
   - Enfocat inicialment només en Android
   - Requereix permisos de càmera

## Èxit del Projecte

El projecte es considerarà exitós quan:
- L'aplicació funcioni correctament en dispositius Android
- La classificació d'imatges sigui precisa (model MobileNet)
- Funcioni sense connexió a internet
- La documentació sigui completa i segueixi la metodologia spec-driven
