Ce projet doit permettre à un utilisateur, **mono ou multi propriétaire**, **gestionnaire** de colocation, de gérer au mieux ses charges au réel et de les facturer aux **colocataires**.

PERSONAS :
- propriétaire
- gestionnaire
- colocataire

USE CASES :
- définir son rôle ( proprio / gestionnaire / locataire )
- estimer le delta chharges réelles / charges provisionnées 
    - global
    - par bien
    - par locataire
- lancer une régularisation, la valider ou pas )
- gérer les actifs ( append / edit ) :
    - ajouter
    - modifier
    - archiver 
- gérer les locataires ( append / edit ) :
    - ajouter
    - modifier
    - archiver 
- choisir un actif
- Proposer un beau dataviz
    - par bien, vue globale et des périodes de temps pour les locataires, les régularisations, les factures ( montant, date debut / date fin )
    - par locataire ( date entrée, total des charges versées ce jour, bail en cours/finis ) 
 - un tableau avec un recap des chiffres
    - taux occupation
    - chambres disponibles
    - des moyennes ( charges, globales, par type ) 
Pour ce faire, on doit pouvoir avoir un visuel quand à la situation.
Qui a payé quoi ? Quelles sont les périodes de charges couvertes par les colocataires ? Quelles est donc la situation actuelle. Au global, sur le bien ? Par colocataire ? 
Ceci doit pouvoir permettre au gestionnaire de répondre à ces questions :
    - est-il nécessaire de faire un appel de charge ?
    - y a t-il un colocataire en retard sur les charges .. ou en delta trop important. Seuil d'alerte ?

CAS SPECIFIQUE :
- arrêt de paiement du loyer et/ou des charges par le locataire 
- ajouter une facture doit mettre à jour la **pertinence de régul**


- PB
    - Différents types de charges suivant les projets ( mix eau / elec / gaz / internet / ménage / entretient espace verts / autre collectif / autre individuel )
    - Chaque type de charge dispose de :
        - sa propre périodicité ( en général mensuelle, bimensuelle, ou trimestrielle )
        - du réel / estimatif ( pour faciliter les appels de charges, favoriser une facturation au réel )

- Les colocataires :
    - ENTREE : à une date données
    - INTERMEDIAIRE : régularisation de charges
    - SORTIE : à une date prévue initiale ( faux départ _ )
        - à cette date prévue, soit :
             - le départ est maintenue et le bail se termine, ce qui permet de se projeter sur la régularisation de clôture des charges.
             - le départ est annulé, le bail continue, et une régularisation de charge est possible. 
        - au départ locataire, les factures ne couvrent pas intégralement la période locative ... soit :
            - clôture de charge arbitraire
            - attente des factures et clôture de charges au réel

PRINCIPE GENERAL DE LA METHODE POUR LES REGULARISATIONS DE CHARGES ( APPEL ou CLOTURE ) :
- CAS INITIAL :
    - aucune régularisation existante : test sur {}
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


REGULARISATION :
La méthode de calcul peut varier. 
- un prorata 'basique', on divise par le nombre de colocataire. Adapté dans des configurations avec de la  hauteur, ou la masse chauffée floute les deltas de surface ( les petites surfaces profitent du volume général ).
- un prorata 'surfaciel', ou la surface sera proratisée entre ( A ) la surface commune et ( B ) la somme de surfaces privées. 
    - A : on divise ce pro rata par le nombre de colocataires
    - B : la part de facture à affecter à cette surface est proratisée selon la surface des chambres
 
Une régularisation se compose des factures requises disponibles sur une **période idéale** donnée.
Concept de **pertinence de régul**. Une régul est pertinente si, au moins, pour un type de charge, une facture dépasse la date d'arrêt de la dernière régul pour ce type de charge.
Elle peut etre cloturable ou non.
Elle peut concerner des charges 'fractionnables' ou non ( individuelles ).

Une régularisation peut etre considérée  naturelle si elle est 'pertinente', c'est le cas lorsque de nouvelles factures apparaissent. On peut estimer que chaque nouvelle facture ouvre la voie vers une nouvelle régularisation.
Une régularisation peut aussi ** forcée ( arbitraire )**. Dans les cas intermédiaires comme de clôture. Dans les sous-cas suivants :
- on cherche à couvrir la période aveugle :
     - avec un montant arbitraire ( en accord avec le locataire )
     - avec une moyenne calculée sur la base des charges existante ( moyenne sur la période de bail du colocataire )
- on renonce à la période aveugle


! La **période aveugle**, si elle est ignorée, consiste, ni plus ni moins en un cadeau fait au locataire.

Principe général : 
- On cherche les factures disponibles ( overlap ) sur la **période maximale** :
     - cas intermédiaire : la date du jour
     - cas clôture : la date de fin du bail 
- Lors d'une régul., on vérifie la précédente, car certaines factures à échéances longues peuvent manquer ... 
En vérité, la date de départ d'une régul pour un type de charge peut être antérieure à la date de la regul en cours.
 
- CAS INITIAL :
    - Bail en cours, régul standart : 
        - Période idéale  : date début de bail .. date demande régularisation
    - Bail cloturé, clôture de charge :
        - Période idéale : date début de bail .. date fin de bail
        - pb : 
            - délai avant émission des factures couvrant la période.
            - Concept de **régularisation forcée**, plusieurs natures possibles :
                - Arbitraire Libre : Accord amiable avec le locataire ( service rendu, dégradation à imputer .... )
                - Arbitraire Lissé : le période manquante de la période idéale est estimée sur une moyenne précédente ( possible si ) minima une année de facture

- CAS INTERMEDIAIRES ( une régul à déjà été opérée pour ce locataire ) :
    - 

- CAS FINAL ( **Clotûre de charges** ) :
    - regul **Cloturable** ( si, pour tout type de facture, les périodes couvrent ( dab bail > fin bail OU date derniere regul > fin bail )   
Cloturable ( regul normale, sinon, possibilité de regul forcee ) 
    - Période idéale  : 
        - de : date début de bail OU, pour chaque type facture  .. date d'arret de la dernière regul
        - à : date fin de bail
PS : Il peut manquer un type de charge lors de la clôture de charge ( ultime régularisation )


Une régularisation normale est réputée Cloturée ssi pour chaque facture obligatoire, l'union des périodes couvertes ds la table ligne_regul couvre la période de présence du locataire.
Ceci est faux dans le cas d'une régularisation forcée/amiable qui enfreint cette règle initiale. 



TABLES :
- COLOCATAIRES
- CHARGES ( les factures ne doivent pas se recouvrir ( no overlap && is FALSE ) et être adjacente ( -|- is TRUE ) 
- CONFIG
- REGULARISATION type : appel ou cloture ( au réel, forcée arbitraire ) 
- LIGNE_REGULARISATION