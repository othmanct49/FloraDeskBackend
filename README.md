Modèle des tables  :
plante (id pk , nom , #categorie.id , prix ,stock, seuil_alerte )

categorie (id pk , nom)

fournisseur (id pk , nom , ville , telephone) 

client (id pk , nom , ville , telephone , email )

commande (id pk , date_commande , status_commande , #client_id)

planet_fournisseur (#plante_id , #fournisseur_id, prix_achat  )

       pk = (fournisseur_id , plante_id )
       
plante_commande (#plante_id , #commande_id , quantite , prix_unitaire )

       pk = (commande_id , plante_id)

