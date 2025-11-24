# Minimal Drift Pattern (Modèle de dérive minimale)

- [Version anglaise (README.md)](./README.md)
- [Version japonaise (README_ja.md)](./README_ja.md)
- [Version chinoise (README_zh.md)](./README_zh.md)
- [Version espagnole (README_es.md)](./README_es.md)
- [Version portugaise (README_pt.md)](./README_pt.md)
- [Version russe (README_ru.md)](./README_ru.md)
- [Version hindi (README_hi.md)](./README_hi.md)
- [Version arabe (README_ar.md)](./README_ar.md)

## Conclusion (points clés en premier)

![figure1](./figure1.drawio.png)

Le **Minimal Drift Pattern** (modèle de dérive minimale) est une méthode générique permettant de refléter les nouvelles modifications sous forme de « diffs » minimaux tout en maintenant la relation entre une source (S) et une destination (D).
Il met l'accent sur une approche « inertielle » de l'édition, où l'intention et la structure d'origine (par exemple, traductions, commentaires ou images) sont préservées autant que possible lors des mises à jour.

Bien qu'il puisse être particulièrement utile avec les flux de travail basés sur l'IA, tels que les grands modèles de langage (LLM) ou les modèles de vision-langage (VLM), il s'applique également à tout processus d'édition impliquant un humain dans la boucle (human-in-the-loop).
Dans ce document, nous illustrerons son fonctionnement avec l'exemple le plus simple : la traduction de commentaires en anglais et en japonais dans le code.

---

## 1. Introduction

Dans le développement logiciel et la maintenance de documentation, **« l'information source (S) et son information correspondante (D) »** peuvent initialement être cohérentes, mais peuvent se désynchroniser si l'une des deux est mise à jour sans l'autre.
Ce problème devient encore plus perceptible lorsque l'automatisation (par exemple, la traduction automatique ou la génération basée sur LLM) est impliquée — à chaque mise à jour d'un côté, l'autre peut commencer à dériver, entraînant des incohérences répétées.

Le **Minimal Drift Pattern** définit explicitement la cohérence entre S et D. Lorsque vous effectuez des modifications, vous visez à maintenir le « diff » (différence) au minimum, réduisant ainsi le risque que les deux côtés s'éloignent l'un de l'autre au fil de multiples mises à jour.

---

## 2. Définition du problème

### 2.1 Source (S) et destination (D)

- **S** : Un élément d'un certain domaine (par exemple, commentaires anglais d'origine)
- **D** : Un élément d'un autre domaine (par exemple, commentaires japonais)

Lorsque ces deux éléments ont une relation de correspondance, nous la désignons à l'aide de la fonction suivante :

$$
Consistent(s, d) =
\begin{cases}
1 & \text{(si s et d sont dans une relation de correspondance valide)} \\
0 & \text{(s'ils ne le sont pas)}
\end{cases}
$$

### 2.2 Consistent et Diff

- **Consistent(s, d)** : Une fonction binaire indiquant si une source $s$ et une destination $d$ sont en correspondance correcte.
- **Diff(s', s'')** : Une fonction à valeur réelle mesurant le degré de différence entre deux éléments sources $s'$ et $s''$. Une valeur plus grande signifie une différence plus importante.

Ces fonctions **ne sont pas limitées aux LLM ou VLM**. Vous pouvez simplement utiliser une métrique de distance de chaînes pour le texte, ou des différences au niveau des pixels pour les images — tout ce qui a du sens pour votre projet.

---

## 3. Vue d'ensemble du Minimal Drift Pattern

### 3.1 Motivation

- Même si vous alignez la source et la destination une fois, au fil du temps, un côté peut changer, provoquant des incohérences.
- Régénérer complètement la destination avec la traduction automatique ou une approche automatisée peut entraîner des changements radicaux, rendant plus difficile la maintenance ou le suivi des différences au fil du temps.
- Le **Minimal Drift Pattern** propose des flux de travail d'édition qui maintiennent les mises à jour minimales, garantissant que vous maintenez ou restaurez rapidement les relations `Consistent`.

### 3.2 Flux de travail typique

1. **Vérifier la correspondance existante**
   Supposons $Consistent(s_0, d_0) = 1$ pour une source $s_0$ et une destination $d_0$.
2. **La destination est modifiée**
   Par exemple, l'utilisateur change $d_0$ en $d_1$.
3. **Mettre à jour la source**
   Vous devez trouver une source $s$ telle que `Consistent(s, d_1) = 1`. Parmi tous les choix possibles, vous choisissez le $s$ qui minimise `Diff(s, s_0)` pour maintenir la dérive aussi petite que possible.
4. **Effectuer la modification**
   Si vous utilisez un LLM, vous pouvez lui demander avec un prompt « n'incorporer que les changements minimaux nécessaires ».
   Si vous le faites manuellement, vous vous concentrez sur la copie des seules modifications exactes effectuées de l'autre côté.

---

## 4. Cas d'usage

Bien que nous nous concentrions sur **la traduction de commentaires de code** comme exemple principal, vous pouvez appliquer ce modèle à de nombreux autres scénarios.
Nous vous encourageons également à proposer **de nouveaux cas d'usage via les Issues** si vous découvrez des scénarios supplémentaires où cette méthode peut être bénéfique.

### 4.1 Traduction de commentaires de code (cas d'usage 1)

- **S :** Commentaires anglais dans un programme
- **D :** Commentaires japonais dans un programme
- **Consistent :** Si les commentaires anglais et japonais correspondent correctement
- **Diff :** Quantité de changement dans les commentaires anglais (par exemple, formulation, structure, etc.)

#### 4.1.1 Exemple spécifique

- **Japonais (d_0) :**
  > TODO: ユーザー ID の生成方法を UUID などを使用して安全な実装に変更します。

- **Anglais (s_0) :**
  > TODO: Change the user ID generation method to a secure implementation using UUID or similar.

Imaginez maintenant que nous modifions le texte japonais (d_0) comme suit, en ajoutant « v4 » :

- **Japonais (d_1) :**
  > TODO: ユーザー ID の生成方法を UUID **v4** などを使用して安全な実装に変更します。

Une traduction automatique naïve pourrait modifier considérablement la structure de la phrase en anglais. Cependant, le **Minimal Drift** nous encourage à conserver la phrase anglaise d'origine et à n'ajouter que la partie « v4 ».

#### 4.1.2 Exemple d'implémentation (prompt de traduction)

Voici un exemple de prompt pour un LLM qui lui demande de produire une traduction avec un diff minimal :

> **Prompt (exemple) :**
> ```
> On vous donne les textes suivants.
> À partir de là, traduisez la phrase japonaise 1 de manière appropriée pour créer la phrase anglaise 1.
>
> - Phrase japonaise 0
> - Phrase anglaise 0 (Il s'agit d'une traduction de la phrase japonaise 0)
> - Phrase japonaise 1 (une réécriture partielle de la phrase japonaise 0)
>
> Vous devez suivre les étapes ci-dessous pour compléter la traduction.
>
> Étapes :
> - Tout d'abord, examinez de manière exhaustive les changements effectués de la phrase japonaise 0 à la phrase japonaise 1.
> - Ensuite, traduisez tous ces changements dans la phrase anglaise.
> - Rapportez la traduction résultante comme phrase anglaise 1.
>
> Suivez ces règles :
> - Minimisez les changements de la phrase 0 à la phrase 1. N'apportez aucun changement à la structure de la phrase sauf si nécessaire.
> - Assurez-vous que le changement de la phrase japonaise et le changement de la phrase anglaise sont identiques sans omissions. C'est-à-dire, assert (phrase anglaise 1 - phrase anglaise 0) == (phrase japonaise 1 - phrase japonaise 0).
> ```

Ce prompt indique clairement au LLM d'**appliquer uniquement les différences essentielles** dans la traduction anglaise, en préservant autant que possible la structure de la phrase d'origine tout en ajoutant la nouvelle partie « v4 ».

---

### 4.2 Génération automatique de code (cas d'usage 2)

- **S :** Code source
- **D :** Commentaires (en japonais ou en anglais)
- **Consistent :** Si le code et les commentaires correspondent
- **Diff :** Dans quelle mesure le code lui-même a changé

Si un outil de génération réécrit radicalement le code, vous pourriez perdre l'alignement avec les commentaires existants. L'application de ce modèle aide à minimiser l'écart entre le code et la documentation.

### 4.3 Génération automatique d'images (cas d'usage 3)

- **S :** Une image générée
- **D :** Le prompt utilisé pour générer cette image
- **Consistent :** Si l'image et le prompt correspondent
- **Diff :** La différence dans les images (au niveau des pixels ou conceptuel)

En modifiant itérativement les prompts de manière minimale, vous pouvez conserver une grande partie du style ou du contenu de l'image précédente tout en effectuant de petits ajustements.

### 4.4 Autres applications

Le Minimal Drift Pattern s'applique à **tout scénario où vous maintenez deux éléments correspondants (S et D) et ne souhaitez que des modifications partielles**.
N'hésitez pas à ouvrir une **Issue** si vous avez d'autres idées !

---

## 5. Vue d'ensemble visuelle

Voici un simple diagramme Mermaid illustrant comment les sources, les destinations et Consistent interagissent :

```mermaid
flowchart LR
    A[(s0 in S)] -- "Consistent(s0,d0)=1" --> B[(d0 in D)]
    B -- "modifié → d1" --> B2[(d1 in D)]
    A -- "on veut → s1" --> A2[(s1 in S)]
    A2 -- "Consistent(s1,d1)=1 & Diff(s1,s0) minimisé" --> B2
```

1. Initialement, $s_0$ et $d_0$ sont cohérents (`Consistent = 1`).
2. Une fois que $d_0$ change en $d_1$, nous recherchons $s_1$ tel que `Consistent(s1, d1) = 1`.
3. Nous éditons $s_0$ en $s_1$ de sorte que $\mathrm{Diff}(s_1, s_0)$ reste aussi petit que possible.

---

## 6. Conseils d'implémentation

1. **Définir la fonction Diff**
   - Pour le texte, envisagez d'utiliser la distance d'édition ou une métrique de similarité sémantique.
   - Pour les images, vous pourriez utiliser des différences au niveau des pixels ou des caractéristiques de niveau supérieur.

2. **Critères de cohérence**
   - Pour les traductions, vous pourriez vous appuyer sur une vérification de traduction automatique plus une révision humaine.
   - Pour le code vs les commentaires, vous pourriez vous appuyer sur des tests ou d'autres étapes de validation.
   - Les spécificités dépendent des besoins de votre projet.

3. **Flux de travail d'édition**
   - Avec un LLM, donnez-lui des instructions explicites : « N'intégrez que les changements que vous détectez ; préservez la structure précédente. »
   - Avec l'édition manuelle, appliquez le même principe : n'intégrez que les diffs exacts de l'autre côté.

---

## 7. À propos

- **Nom du modèle :** Minimal Drift Pattern (Modèle de dérive minimale)
- **Dépôt :** [minimal-drift-pattern](https://github.com/inoueakimitsu/minimal-drift-pattern)
- **Auteur :** Akimitsu Inoue
