# Journal de la séance 1 : HTML, CSS et Bootstrap

| | |
|---|---|
| **Numéro ETU** | 2539 |
| **Nom et prénom** | Ramanandraitsiory Andry Hasina Jean Yves |
| **Date** | 22/12/2026 |
| **Durée réelle** | |
| **Dépôt public** | [https://github.com/hasinajy/itu-m1-2539-harmonisation-competence](https://github.com/hasinajy/itu-m1-2539-harmonisation-competence) |
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md` |
| **Dernier commit** | |

---

## 1. Avant de commencer (3 min)

Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☐ | [x] |
| Formulaire HTML | ☐ | ☐ | ☐ | [x] |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☐ | [x] |
| Grille Bootstrap | ☐ | [x] | ☐ | ☐ |
| Tests responsive | ☐ | ☐ | [x] | ☐ |

---

## 2. Journal des étapes

Une ligne par étape, remplie pendant le travail.

| Heure | Partie | Actions réalisées | Difficulté rencontrée | Solution trouvée |
|---|---|---|---|---|
| 15:30 | 1 | implémentation de la partie 1 (liste.html) | serveur de validation w3c down (`503`) et blocage `ERR_PNPM_IGNORED_BUILDS` sur `vnu-jar` | installation locale de `vnu-jar` via `pnpm` |
| 16:15 | 2 | implémentation de la partie 2 (formulaire.html) | auncune | aucune |
| 16:20 | 3 | implémentation de la partie 3 (bootstrap) | avertissement vnu (absence de <h1> après avoir gardé le brand en <a>) | Passer le titre principal dans <main> en <h1> |
| | 4 | | | |
| | 5 | | | |
| | 6 | | | |

### Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> Réponse : Cette balise force les navigateurs mobiles à utiliser la largeur CSS réelle de l'appareil (au lieu de simuler un écran d'ordinateur d'environ 980 px et de dézoomer), afin que le texte reste lisible et que le CSS responsive fonctionne correctement.

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> Réponse : L'attribut id est utilisé côté client (HTML, CSS, JavaScript) pour identifier un élément de manière unique dans la page. L'attribut name est utilisé côté serveur lors de l'envoi du formulaire : c'est lui qui définit la clé envoyée dans la requête HTTP, et donc c'est name qui servira à PHP pour récupérer la valeur.

**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Réponse :

---

## 3. Journal IA

Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.

### Échange n° 1
* **Partie / niveau** : Partie 1, Niveau 1
* **Essai seul avant le prompt** (durée, résultat) : ~10 min — test du validateur W3C en ligne (`503 Service Unavailable`), puis ajout de `vnu-jar@26.12.17` avec `pnpm` bloqué par `ERR_PNPM_IGNORED_BUILDS`
* **Prompt envoyé** : « Error: ERR_PNPM_IGNORED_BUILDS ... Ignored build scripts: vnu-jar@26.12.17 »
* **Réponse retenue** (résumé) : Autoriser le script post-installation de `vnu-jar` via `pnpm approve-builds` (ou `pnpm.onlyBuiltDependencies` dans `package.json`), relancer `pnpm rebuild vnu-jar`, puis exécuter `pnpm exec vnu --format text liste.html`
* **Réponse rejetée ou modifiée**, avec la raison : Aucune rejetée ; l'option `pnpm.onlyBuiltDependencies` est préférée à l'invite interactive uniquement si le dépôt est partagé ou automatisé (CI)
* **Vérification effectuée** : Vérification de la sortie `pnpm exec vnu --format text liste.html` (et contrôle de `java -version` si un runtime Java 17+ est déjà présent)
* **Apprentissage** : Avec pnpm, les scripts `postinstall` des paquets comme `vnu-jar` sont bloqués par défaut et doivent être explicitement approuvés pour préparer l'exécution hors ligne.

### Échange n° 2

- **Partie / niveau** :
- **Essai seul avant le prompt** :
- **Prompt envoyé** :
- **Réponse retenue** :
- **Réponse rejetée ou modifiée** :
- **Vérification effectuée** :
- **Apprentissage** :

*(Dupliquez le bloc autant de fois que nécessaire.)*

---

## 4. Erreurs et corrections

| Symptôme ou message | Cause trouvée | Correction | Comment l'éviter |
|---|---|---|---|
| | | | |

---

## 5. Défi de niveau 3 (si réalisé)

- **Défi choisi** (A, B, C ou D) :
- **Démarche suivie** :
- **Résultat** (captures dans `journal/seance-01/captures/`) :
- **Limites constatées** :

Pour le défi C (Tailwind), complétez la comparaison :

| Critère | Bootstrap | Tailwind |
|---|---|---|
| Nombre de classes sur la page liste | | |
| Lisibilité du HTML | | |
| Rapidité pour obtenir un premier résultat | | |
| Liberté de personnalisation | | |

---

## 6. Auto-évaluation finale (sans IA, de mémoire)

**1. Quatre balises sémantiques de structure et leur rôle**

> 

**2. Pourquoi associer `label` et champ avec `for` et `id` ?**

> 

**3. Effet de `col-md-6` à 500 px, puis à 900 px**

> 

**4. Différence entre `container` et `container-fluid`**

> 

**5. Priorité entre `style.css` et Bootstrap pour une même propriété**

> 

**6. Intérêt et coût d'un framework CSS**

> 

---

## 7. Bilan

- **Une notion maintenant claire** :
- **Une notion encore floue** :
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) :
- **Part du travail assistée par l'IA** (estimation en %) :
- **Question à poser en début de séance 2** :

### Niveau perçu après la séance

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☐ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☐ | ☐ |
| Grille Bootstrap | ☐ | ☐ | ☐ | ☐ |
| Tests responsive | ☐ | ☐ | ☐ | ☐ |

---

## 8. Liste de contrôle avant rendu

- [ ] Pages validées sans erreur
- [ ] Numéro ETU renseigné en tête de journal
- [ ] Journal placé dans `journal/seance-01/` du dépôt public
- [ ] Captures à 360, 768 et 1280 px dans `journal/seance-01/captures/`
- [ ] Sources placées dans `seance-01/`, commits poussés
- [ ] Tag `seance-01` créé et poussé
