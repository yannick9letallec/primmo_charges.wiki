Ce projet doit permettre à un utilisateur, propriétaire ou gestionnaire de colocation, de gérer au mieux ses charges au réel et de les facturer aux colocataires.

Pour ce faire, on doit pouvoir avoir un visuel quand à la situation.
Qui a payé quoi ? Quelles sont les périodes de charges couvertes par les colocataires ? Quelles est donc la situation actuelle. Au global, sur le bien ? Par colocataire ? 
Ceci doit pouvoir permettre au gestionnaire de répondre à ces questions :
    - est-il nécessaire de faire un appel de charge ?
    - y a t-il un colocataire en retard sur les charges .. ou en delta trop important. Seuil d'alerte ?

- PB
    - Différents types de charges suivant les projets ( mix eau / elec / gaz / internet / ménage / entretient espace verts / autre collectif / autre individuel )
    - Chaque type de charge dispose de :
        - sa propre périodicité ( en général mensuelle, bimensuelle, ou trimestrielle )
        - du réel / estimatif ( pour faciliter les appels de charges, favoriser une facturation au réel )

- Les colocataires :
    - ENTREE : à une date données
    - INTERMEDIAIRE : régularisation de charges
    - SORTIE : à une date incertaine ( _ TODO : cas des faux départ _)
        - au départ locataire, les factures ne couvrent pas intégralement la période locative ... soit :
            - clôture de charge arbitraire
            - attente des factures et clôture de charges au réel

PRINCIPE GENERAL DE LA METHODE POUR LES REGULARISATIONS DE CHARGES ( APPEL ou CLOTURE ) :
- CAS INITIAL :
    - aucune régularisation existante {}
    - au bout de quelques mois, regul type appel de charge :
        - date initiale = date debut bail
        - date finale = date de création de la régularisation 
        - recherche des factures ( parmi les factures obligatoire ) existant sur ces dates disponibles et imputation au colocataire 
    - bail court ( <6 mois ) avec fin de bail. Idem précédent mais : 
        - date finale = date fin de bail
- pour chaque facture
    - Pour chaque période couverte par une facture :
        - journalisation de la facture
        - imputation au colocataire par division du montant journalier / nb_colocataire présents jour J 
    - CAS FINAL
        - date début période régularisation = date début bail si régularisation = {}, sinon date 

Les périodes couvertes dans la table ligne régularisation dépendent : 
    - des factures disponibles au moment de la régularisation
Il peut donc, pour une régularisation en manquer ...
Lors de la prochaîne régularisation, s'il manque un des types de charges obligatoires à une régularisation, alors on cherche la date d'arrêt de ce type de charge, dans la régul précédente ... ce jusqu'à la date de début du bail si aucune régul ne comporte la type de charge. Ce qui peut arriver pour l'eau, avec des périodes de 6 mois ... ).


Une régularisation normale est réputée Cloturée ssi pour chaque facture obligatoire, l'union des périodes couvertes ds la table ligne_regul couvre la période de présence du locataire.
Ceci est faux dans le cas d'une régularisation forcée/amiable qui enfreint cette règle initiale. 



TABLES :
- COLOCATAIRES
- CHARGES ( les factures ne doivent pas se recouvrir ( no overlap && is FALSE ) et être adjacente ( -|- is TRUE ) 
- CONFIG
- REGULARISATION type : appel ou cloture ( au réel, forcée arbitraire ) 
- LIGNE_REGULARISATION