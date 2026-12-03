# Demande de départ

> Fais-moi un écran moderne et épuré pour rechercher des produits locaux, avec des filtres simples, une liste de produits claire et un panier accessible facilement depuis l'en-tête.

# Version A (retenue)

## Surface produit

Écran de recherche de produits pour la plateforme Panier Local.

Fonctionnalités :

- Champ de recherche
- Filtres (catégorie, producteur, prix)
- Liste de produits avec photo, nom, prix et bouton d'ajout au panier
- Accès au panier depuis l'en-tête avec compteur d'articles

### Croquis ASCII

```text
+------------------------------------------------------+
| Logo     Recherche produits...          Panier (3)   |
+------------------------------------------------------+

+---------+--------------------------------------------+
| FILTRES | PRODUITS                                  |
|         |                                            |
| Catég.  | [Photo] Tomates bio       2,50 € [+]      |
| Prix    |                                            |
| Prod.   | [Photo] Carottes          1,80 € [+]      |
|         |                                            |
|         | [Photo] Pommes            3,20 € [+]      |
|         |                                            |
+---------+--------------------------------------------+
```

## Contexte d'usage

L'utilisateur consulte rapidement des produits locaux depuis son ordinateur ou sa tablette afin de préparer une commande. Son objectif principal est de trouver un produit puis de l'ajouter au panier en quelques clics.

## Contraintes et goût

- Interface moderne et épurée
- Recherche immédiatement visible
- Produits mis en avant visuellement
- Peu d'éléments décoratifs
- Lecture rapide
- Couleurs naturelles évoquant les producteurs locaux

### Pourquoi cette hiérarchie est retenue

La liste de produits occupe la plus grande surface de l'écran et se trouve au centre de l'attention. Les filtres restent visibles mais secondaires. Les leviers utilisés sont la taille des zones et leur position.

---

# Version B (écartée)

## Surface produit

Écran de recherche de produits pour la plateforme Panier Local.

Fonctionnalités :

- Champ de recherche
- Filtres (catégorie, producteur, prix)
- Liste de produits avec photo, nom, prix et bouton d'ajout au panier
- Accès au panier depuis l'en-tête avec compteur d'articles

### Croquis ASCII

```text
+------------------------------------------------------+
| Logo     Recherche produits...          Panier (3)   |
+------------------------------------------------------+

+------------------------------------------------------+
|                    FILTRES                           |
| Catégorie | Producteur | Prix | Disponibilité        |
+------------------------------------------------------+

+------------------------------------------------------+
| [Photo] Tomates bio      2,50 €      [+]            |
+------------------------------------------------------+
| [Photo] Carottes         1,80 €      [+]            |
+------------------------------------------------------+
| [Photo] Pommes           3,20 €      [+]            |
+------------------------------------------------------+
```

## Contexte d'usage

L'utilisateur consulte rapidement des produits locaux depuis son ordinateur ou sa tablette afin de préparer une commande. Son objectif principal est de trouver un produit puis de l'ajouter au panier en quelques clics.

## Contraintes et goût

- Interface moderne et épurée
- Recherche immédiatement visible
- Produits mis en avant visuellement
- Peu d'éléments décoratifs
- Lecture rapide
- Couleurs naturelles évoquant les producteurs locaux

### Pourquoi cette hiérarchie est écartée

Les filtres prennent trop d'importance grâce à leur taille et à leur position en haut de l'écran. Ils concurrencent visuellement les produits alors que ceux-ci devraient être prioritaires.