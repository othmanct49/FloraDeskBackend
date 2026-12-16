## Le modèle des tables

```
plante (id PK, nom, #categorie, prix, stock, seuil_alerte)
categorie (id PK, nom)
fournisseur (id PK, nom, ville, telephone)
client (id PK, nom, ville, telephone, email)
commande (id PK, date_commande, status_commande, #client_id)
plante_fournisseur (#plante_id, #fournisseur_id, prix_achat)
    PK = (fournisseur_id, plante_id)
plante_commande (#plante_id, #commande_id, quantite, prix_unitaire)
    PK = (commande_id, plante_id)
```