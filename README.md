# TCG_PREORDER — veille des nouveautés et restocks TCG

[Tous les projets](https://github.com/BackupBackupFede)

Surveille des boutiques européennes de cartes à collectionner et signale sur Telegram deux événements,
pour les produits scellés en anglais ou en japonais :

- **Nouveau** : un produit apparaît au catalogue (précommande, nouveauté).
- **Restock** : un produit connu redevient disponible.

Le prix est affiché dans l'alerte, mais ne déclenche rien.

## Fonctionnement

Le script lit le catalogue public `/products.json` de chaque boutique Shopify et le compare au relevé
précédent. Pas de navigateur, pas de contournement d'anti-bot. Une boutique en panne n'est signalée
qu'une fois, jusqu'à ce qu'elle réponde de nouveau.

| Fichier | Contenu |
|---|---|
| [`tools/skuwatch.py`](tools/skuwatch.py) | Le script (bibliothèque standard Python uniquement) |
| [`data/watchlist.csv`](data/watchlist.csv) | Les boutiques ; seules celles en `actif` sont surveillées |
| [`data/skuwatch_state.json`](data/skuwatch_state.json) | Le dernier relevé (généré, ne pas modifier à la main) |
| [`watchlist.md`](watchlist.md) | Notes sur le choix des boutiques |

## Lancer

```bash
python tools/skuwatch.py          # boutiques actives
python tools/skuwatch.py --banc   # + les boutiques à l'essai
```

Le premier passage enregistre un relevé de référence, sans alerte. Pour recevoir les messages, définir
`TELEGRAM_TOKEN_2` et `TELEGRAM_CHAT_ID_2` ; sinon, tout s'affiche dans le terminal.
Sur GitHub Actions, le passage est planifié de 6 h à 21 h UTC.

## Vous gérez une boutique ?

Le bot s'identifie comme `FlippingResearchBot` et attend une seconde entre deux pages d'un même site. Pour ne
plus être consulté, ouvrez une [issue](https://github.com/BackupBackupFede/TCG_PREORDER/issues) : la boutique sera retirée.

---

Voir aussi : [FRESH_TAPE](https://github.com/BackupBackupFede/FRESH_TAPE) · [ROTATION](https://github.com/BackupBackupFede/ROTATION)
