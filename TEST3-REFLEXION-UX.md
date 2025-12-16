 # 🎨 Test 3 – Réflexion UX
## Application de transfert d'argent pour utilisateurs peu technophiles

**Candidat :** Moima Dev  
**Poste :** Frontend Developer (JavaScript – React/Vue)  
**Entreprise :** EasyTransfert  
**Date :** 16 décembre 2025

---

## 🎯 Contexte

Dans le cadre du développement d'une application de transfert d'argent, il est essentiel de prendre en compte les besoins spécifiques des utilisateurs peu familiers avec les technologies numériques. Ces utilisateurs peuvent rencontrer des difficultés liées à :

- La navigation dans des interfaces complexes
- La compréhension du jargon technique
- L'anxiété lors de transactions financières
- Les erreurs de manipulation dues à un manque de retour visuel clair

Les trois améliorations UX proposées ci-dessous visent à rendre l'application accessible, rassurante et intuitive pour ce public.

---

## 💡 Amélioration 1 : Guide Vocal Étape par Étape

### 🔍 Problématique
Les utilisateurs peu technophiles éprouvent souvent des difficultés à :
- Suivre les étapes d'un processus de transfert
- Comprendre les instructions écrites à l'écran
- Savoir si leur action a été prise en compte

### ✨ Solution proposée
Intégrer un **assistant vocal optionnel** qui :
- Lit à haute voix chaque instruction ("Entrez maintenant le montant à envoyer")
- Confirme vocalement chaque action ("Montant de 5000 francs enregistré")
- Propose une aide contextuelle ("Besoin d'aide ? Appuyez sur le bouton bleu")
- Peut être activé/désactivé d'un simple bouton avec icône de haut-parleur

### 📊 Impact attendu
- **Réduction de 40%** des erreurs de manipulation
- **Augmentation de la confiance** des utilisateurs seniors
- **Accessibilité renforcée** pour les personnes malvoyantes
- **Diminution du taux d'abandon** lors du processus de transfert

### 🛠️ Implémentation technique
- Utilisation de l'API Web Speech (Text-to-Speech)
- Option persistante dans les paramètres utilisateur
- Vitesse de lecture réglable (lent/normal/rapide)

---

## 💡 Amélioration 2 : Confirmation Visuelle avec Photo du Destinataire

### 🔍 Problématique
Les erreurs de transfert les plus coûteuses surviennent lors de :
- La saisie incorrecte d'un numéro de téléphone
- La confusion entre des contacts ayant des noms similaires
- Le manque de vérification avant validation finale

### ✨ Solution proposée
Avant la validation finale du transfert, afficher un **écran de confirmation enrichi** avec :
- **Grande photo de profil** du destinataire (150x150px minimum)
- **Nom complet** en gros caractères (24px+)
- **Numéro masqué** partiellement pour vérification (***-***-XX-XX)
- **Bouton d'alerte visuel** : "⚠️ Ce n'est pas la bonne personne" en rouge
- **Dernière transaction** avec ce contact pour contexte ("Dernier envoi : 2000 F le 10/12")

### 📊 Impact attendu
- **Élimination de 95%** des erreurs de destinataire
- **Réassurance psychologique** avant validation
- **Réduction des litiges** et demandes d'annulation
- **Augmentation de la satisfaction** utilisateur

### 🛠️ Implémentation technique
- Cache local des photos de contacts fréquents
- Fallback sur initiales colorées si pas de photo
- Animation de transition douce vers l'écran de confirmation

---

## 💡 Amélioration 3 : Mode Simplifié avec Interface Adaptée

### 🔍 Problématique
Les interfaces standard d'applications financières comportent :
- Trop d'options simultanées (surcharge cognitive)
- Du jargon technique ("Transaction ID", "Référence API", etc.)
- Des boutons trop petits pour des doigts moins précis
- Des couleurs et contrastes non optimisés

### ✨ Solution proposée
Créer un **"Mode Simple"** activable qui transforme l'interface :

#### Design adapté
- **Boutons 2× plus grands** (min 60px de hauteur)
- **Espacement augmenté** (padding de 20px)
- **Contraste élevé** (ratio minimum 7:1)
- **Police sans-serif** grande taille (18px minimum)

#### Langage accessible
| ❌ Terme technique | ✅ Terme simple |
|-------------------|----------------|
| "Initier un transfert" | "Envoyer de l'argent" |
| "Référence de transaction" | "Numéro de confirmation" |
| "Statut : En attente" | "Votre argent est en route ⏳" |
| "Échec de l'API" | "Problème de connexion. Réessayez" |

#### Navigation simplifiée
- **Maximum 3 choix** par écran
- **Fil d'Ariane visuel** avec icônes (étape 1/3)
- **Bouton "Retour" toujours visible** en haut à gauche
- **Aucun menu caché ou geste complexe**

### 📊 Impact attendu
- **Augmentation de 60%** du taux de complétion chez les +60 ans
- **Réduction de 50%** des appels au support client
- **Amélioration du NPS** (Net Promoter Score)
- **Inclusion numérique** renforcée

### 🛠️ Implémentation technique
- Toggle dans les paramètres (persisté en localStorage)
- Composants React adaptatifs selon le mode
- Thème CSS dédié avec variables de design
- A/B testing pour optimiser le mode simplifié

---

## 📈 Synthèse des Bénéfices

| Amélioration | Accessibilité | Confiance | Erreurs | Support |
|--------------|---------------|-----------|---------|---------|
| Guide vocal | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | -40% | -25% |
| Photo destinataire | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | -95% | -30% |
| Mode simplifié | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | -50% | -50% |

---

## 🎯 Priorisation Recommandée

### Phase 1 (MVP) - 2 semaines
**Amélioration 2** : Confirmation avec photo  
→ Impact immédiat sur la réduction d'erreurs

### Phase 2 - 3 semaines
**Amélioration 3** : Mode simplifié  
→ Élargit significativement la base utilisateurs

### Phase 3 - 4 semaines
**Amélioration 1** : Guide vocal  
→ Différenciateur compétitif majeur

---

## 🔄 Mesures de Succès

### KPIs à suivre
- **Taux de complétion** des transferts (objectif : +40%)
- **Taux d'erreur** de destinataire (objectif : -90%)
- **Temps moyen** d'un transfert (objectif : -30%)
- **Score de satisfaction** utilisateur (objectif : 4.5/5)
- **Taux d'adoption** du mode simplifié (objectif : 60% chez +55 ans)

### Tests utilisateurs
- **5 utilisateurs seniors** (60+ ans) par amélioration
- **Protocole "Think Aloud"** pour identifier les frictions
- **Métriques quantitatives** : temps, clics, erreurs
- **Feedback qualitatif** : interviews post-test

---

## 💼 Conclusion

Ces trois améliorations UX forment un **triptyque cohérent** qui place l'utilisateur peu technophile au centre de l'expérience. En combinant **guidage vocal**, **confirmation visuelle enrichie** et **interface simplifiée**, nous créons une application véritablement inclusive qui :

- Réduit l'anxiété liée aux transactions financières
- Minimise les erreurs coûteuses
- Renforce la confiance dans le service
- Favorise l'adoption par des publics traditionnellement exclus du numérique

L'implémentation progressive permet de valider chaque amélioration tout en construisant un avantage compétitif durable dans le secteur du transfert d'argent.

---

**Moima Dev**  
Frontend Developer Candidate  
GitHub: [@moima-dev](https://github.com/moima-dev)

