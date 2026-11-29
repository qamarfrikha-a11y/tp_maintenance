# TP Maintenance — Boutique PHP
Projet basé sur le dépôt ultrasamad/shopping-cart avec une interface index.php exécutée en local.

## Organisation Git
Chaque membre travaille sur des branches dédiées puis fusionne via Pull Request.

## Installation locale (WampServer)
1. Copier le dossier `tp_maintenance` dans `C:\wamp64\www\`.
2. Lancer WampServer et ouvrir `http://localhost/tp_maintenance/`.

## Architecture du projet
- `src/` : Classes `Cart`, `SessionStorage` et interface `StorageInterface`.
- `example/` : Vues (`index.php`, `cart.php`), contrôleur (`cart-actions.php`), données (`datastore.php`) et styles (`css/custom.css`).
