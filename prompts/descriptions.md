# Rédaction et vérification des textes — Bouquets (`data/bouquets.json`)

## 1. Prompt utilisé

> Tu rédiges les fiches catalogue du site vitrine d'une fleuriste artisanale à Blois (Fleurs Roussel).
> À partir du fichier `data/bouquets.json`, génère pour chacun des 12 bouquets :
> - `description` : une description courte, chaleureuse et commerciale (1 à 2 phrases, ~100 à 160 caractères), fidèle au ton d'une fleuriste de proximité.
> - `alt` : un texte alternatif descriptif et concis (≤ 100 caractères) pour l'image du bouquet.
>
> Contraintes strictes :
> 1. N'invente aucune information absente des notes (fleurs, couleurs, saisonnalité, livraison, prix).
> 2. Supprime toute donnée personnelle ou privée (noms de clients, adresses personnelles).
> 3. Signale ou retire toute promotion périmée (nous sommes après mai 2026).

---

## 2. Tableau de vérification des textes produits

| Bouquet | Infos issues des notes uniquement ? | Toujours vrai aujourd'hui ? | Publiable sur Internet ? | Longueur adaptée ? | Ton adapté à la cliente ? | Action / Remarque |
|:--|:--:|:--:|:--:|:--:|:--:|:--|
| `bouquet-du-marche` | Oui | Oui | Oui | Oui | Oui | Validé tel quel |
| `roses-anciennes` | Oui | Oui | **Corrigé** | Oui | Oui | **Retiré** : *« Mme Pottier en prend un tous les vendredis pour sa mère, à la résidence des Tilleuls »* (donnée privée / RGPD) |
| `champetre` | Oui | Oui | Oui | Oui | Oui | Validé tel quel |
| `douceur-de-maman` | Oui | **Corrigé** | Oui | Oui | Oui | **Retiré** : *« Livraison offerte (opération de mai 2026) »* (offre expirée — à confirmer avec Madame Roussel) |
| `blanc-pur` | Oui | Oui | Oui | Oui | Oui | Validé (mention sans lys / chats conservée) |
| `le-petit-mot` | Oui | Oui | Oui | Oui | Oui | Reformulé *« à prix doux »* au lieu de *« le moins cher »* |
| `soleil-d-automne` | Oui | Oui | Oui | Oui | Oui | Saisonnalité (septembre à novembre) conservée |
| `hommage` | Oui | Oui | Oui | Oui | Oui | Ton sobre et respectueux adapté au deuil |
| `bienvenue-bebe` | Oui | Oui | Oui | Oui | Oui | Condition d'accord du service maternité conservée |
| `pivoine-poudree` | Oui | Oui | Oui | Oui | Oui | Saisonnalité (mai et juin) conservée |
| `orchidee-blanche` | Oui | Oui | Oui | Oui | Oui | Conseil d'entretien conservé |
| `coup-de-coeur` | Oui | Oui | Oui | Oui | Oui | Validé tel quel |
