# Politique de Confidentialité — Octano

**Dernière mise à jour : 22 octobre 2026**

Octano est une application iOS gratuite, maintenue par un développeur indépendant, qui aide les conducteurs à choisir où faire le plein à partir de données publiques officielles. Cette politique explique, conformément à la Loi Générale de Protection des Données du Brésil (Loi n° 13.709/2018 — LGPD), quelles données sont traitées et comment.

**Responsable du traitement :** Luis Fontinelles — contact : **[fontinelles.com/contact](https://fontinelles.com/contact)**

## Le résumé honnête

Octano **n'a pas de compte, pas de connexion, pas de publicité et ne vend pas de données**. Le contenu que vous créez (prix, votes) reste sur votre appareil.

La **recherche de stations s'effectue entièrement sur votre appareil**, à partir du registre officiel de l'ANP fourni avec l'app : votre localisation **n'est envoyée à personne** pour trouver des stations. Ce qui quitte encore l'appareil : la **région affichée à l'écran**, reçue par Google Maps pour dessiner la carte ; les **coordonnées de départ et d'arrivée**, envoyées à Apple lorsque vous demandez un itinéraire ; et des **données d'usage anonymes**, envoyées à Firebase (Google) pour comprendre comment l'app est utilisée. Les achats de soutien facultatifs sont traités par **Apple** — nous ne voyons jamais les données de votre carte.

## 1. Données traitées par l'app

### 1.1 Localisation (avec votre permission)
- **Pourquoi :** trouver des stations proches, trier la liste par distance et tracer des itinéraires.
- **Comment :** la recherche de stations est effectuée **sur l'appareil lui-même**, à partir du registre officiel de l'ANP stocké localement — votre localisation n'est pas transmise à cette fin. Votre position ne quitte l'appareil que dans deux cas : la **carte** (SDK Google Maps) reçoit la région affichée à l'écran pour dessiner les tuiles, et **Apple** (MKDirections) reçoit le départ et l'arrivée lorsque vous demandez un itinéraire.
- **Base légale :** consentement (vous l'autorisez dans iOS et pouvez le révoquer à tout moment dans Réglages → Confidentialité → Localisation).
- L'app **ne** stocke **pas** d'historique de localisation sur un serveur du développeur.

### 1.2 Caméra (avec votre permission)
- **Finalité :** lire le QR Code ou le texte du ticket fiscal pour obtenir le CNPJ de la station imprimé sur le ticket.
- **Comment :** traitement **entièrement sur l'appareil** (reconnaissance de codes et de texte d'iOS). **Aucune image n'est stockée ni envoyée** à un serveur ; l'app ne conserve que le CNPJ lu, sur l'appareil lui-même, pour ouvrir la consultation.
- **Base légale :** consentement (vous l'autorisez dans iOS et pouvez le révoquer dans Réglages → Confidentialité → Caméra). La fonction est facultative : la liste par distance et la recherche par nom fonctionnent sans caméra.

### 1.3 Données d'usage et de diagnostic (analytics)
- **Quoi :** événements de navigation (écrans visités, temps passé sur chaque écran, appuis sur des boutons comme rechercher, démarrer un itinéraire, ouvrir une station), modèle de l'appareil et version d'iOS, région approximative (à partir de l'IP), et un **identifiant pseudonyme de l'app** généré par Firebase. Nous collectons aussi des rapports de **plantage (crash)** pour corriger les erreurs.
- **Pourquoi :** comprendre comment l'app est utilisée, prioriser les améliorations et corriger les problèmes. Nous **ne** l'utilisons **pas** à des fins publicitaires et **ne** collectons **pas** l'identifiant publicitaire (IDFA).
- **Qui traite :** **Firebase (Google LLC)** — Analytics, Crashlytics, Performance. Les données sont traitées selon la politique de Google.
- **Base légale :** intérêt légitime à améliorer le service ; les données sont pseudonymisées et agrégées.
- **Notifications :** si vous acceptez les notifications, un jeton Firebase Messaging est utilisé uniquement pour les livrer.

### 1.4 Achats intégrés (contributions facultatives)
- L'app propose des **contributions uniques** (« pourboires ») pour soutenir le projet. Elles ne déverrouillent aucune fonctionnalité.
- Le **paiement est traité par Apple** (App Store). Le développeur reçoit uniquement la confirmation de la transaction — **jamais** votre numéro de carte ni de données financières.

### 1.5 Données que l'app NE collecte PAS
Nom, e-mail, téléphone, contacts, photos, images de la caméra, données de carte et identifiant publicitaire (IDFA). Il n'y a ni connexion ni compte.

## 2. Services tiers

| Service | Ce qu'il reçoit | Politique |
|---|---|---|
| Google Maps (Google LLC) | Région affichée à l'écran pour le rendu de la carte ; télémétrie propre au SDK cartographique | [policies.google.com/privacy](https://policies.google.com/privacy) |
| Firebase (Google LLC) | Événements d'usage, diagnostics/plantages et un identifiant pseudonyme de l'app | [firebase.google.com/support/privacy](https://firebase.google.com/support/privacy) |
| Apple (App Store / StoreKit) | Traitement des achats de soutien | [apple.com/privacy](https://www.apple.com/privacy/) |
| Apple (MapKit/MKDirections) | Coordonnées d'origine/destination pour le calcul d'itinéraires | [apple.com/privacy](https://www.apple.com/privacy/) |

## 3. Données publiques affichées par l'app

L'app reproduit **exclusivement** des bases **publiques et officielles** : de l'ANP (inspection, registre des revendeurs et prix), des **Procons régionaux** et du système national **SINDEC/Senacon** (entreprises verbalisées et réclamations fondées) et de l'**IPEM-SP** (pompes certifiées), toujours avec la source et la date. L'app **n'affiche ni avis, ni notes, ni commentaires** de consommateurs, quelle qu'en soit l'origine.

- Les données d'**entreprises** (CNPJ, raison sociale) sont affichées telles qu'elles figurent dans les bases publiques.
- Les **CPF** (identifiant fiscal des personnes physiques) des revendeurs individuels, lorsqu'ils sont présents dans les bases, sont **masqués** par l'app et le pipeline de données — le document complet n'est pas rediffusé.
- Les bases de protection du consommateur contiennent des entreprises (personnes morales), collectées depuis les portails de transparence et les données ouvertes (Loi d'Accès à l'Information).
- Les stations affichées sont celles du **registre des revendeurs de l'ANP**, et chaque registre de contrôle ou sanction affiché est rattaché au **CNPJ** de ce registre — et non à une ressemblance de nom ou d'adresse.

## 4. Vos droits (art. 18 de la LGPD)

Vous pouvez demander la confirmation du traitement, l'accès, la correction ou la suppression des données via notre canal de contact : **[fontinelles.com/contact](https://fontinelles.com/contact)**. En pratique : **désinstaller l'app supprime les données que vous avez créées sur l'appareil** ; la permission de localisation est révocable dans les Réglages iOS ; et vous pouvez désactiver la personnalisation publicitaire/le suivi iOS à tout moment.

Si vous êtes une **personne concernée par des données présentes dans les bases publiques** affichées (par ex. un revendeur personne physique), vous pouvez nous contacter pour réviser l'affichage — et, pour les bases d'origine, exercer vos droits auprès de l'ANP, du Procon ou de l'IPEM.

## 5. Enfants et adolescents

L'app est destinée aux conducteurs titulaires du permis et n'est pas destinée aux mineurs.

## 6. Modifications

Cette politique peut être mise à jour ; la version en vigueur sera toujours à cette adresse, avec la date en haut.
