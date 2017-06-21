20/06/2017

Projet Rennes 2 Prevu et ELS
Données < Koha pls tables : transaction (type prêt renouvellement, site, timestamp
Id exemplaires, site, cote, CB, date de création, type de prêts statut et public cible
Id notice, PPN, titre, auteur, (§700+PPN auteur), collection, ISBN
Catégorie lecteur statut, type (hébergé= attribut LDAP), code étape, discipline, SISE, cycle universitaire, affectation chercheurs, diplôme, campus, établissement.

2012-2017 (1,

Identifiant non unique
Retours pas mis ms peut être intéressant p// aux rythmes universitaires

Ville, Myriam : SCD Antilles Poldoc Horizon
Minot, Gabrielle : SCD Marne la Vallée 
Pichenot, François : Médiathèque de Roubaix, Koha
Boisselet, Romain : université catholique de Lille SIGB sur base Oracle
Jamet, Patricia : Rennes 2 indicateurs évaluation

Prévu :
Ville de Paris (symphonie) < scripts Koha => set de données avec des visualisations déjà paramétrées

Ajout d’une brique WebApp à ELS
Niveau élevé ELS + WebApp Javascript + ajout de visualisation conçue via Kibana

Étapes : quel scénario (voire pls) mettre en place sur quels types d’objet ?

Utiliser ELS pour faire des visualisations hors Kibana (utiliser les API)

Scénarios : enrichissement, outil d’aide à la décision, 

Roubaix : Atteignent leurs limites : données de prêt chargées (à peu près comme celles de Julien)
Propose un index avec plusieurs types

Suggestion: réaliser des scénarios en fonction des utilisateurs finaux : étudiants, direction, gestionnaires de collections

BDP des Côtes d’Armor a mis toutes ses données en open data

    
    Le scénario c'est la contextualisation d'un besoin
    
    
    Propositions de scénarios
    - Chercheurs: identifier les livres transversaux
    - Titres des ouvrages: usage du mot écran dans la littérature (projet de recherche)
    - Bibliothécaire: 4 ou 5 viz classiques filtrées par secteur (viz et facettes déjà identifiées) = Dashboard bibliothécaire
    - Calendrier des rythmes universitaires
    - Domaines des ouvrages et des étudiants (interdisciplinarité)
    - Service usager (lien avec Moodle ou libguides): ouvrages empruntés par d'autres étudiants de la discipline
    - Affichage dynamique des prêts en temps réel
    - Pilotage: corrélation entre niveau des lecteurs et niveau défini par les acquéreurs
    - Document unique: combien de docs uniques sortis, par domaine disciplinaire
    - Prêts / date d'édition = visualisation par âge des collections (ajouter date de création de la notice voire exemplaire)
    Nuance à apporter car les prêts par date dépendent de l'âge des collections d'où la nécessité d'avoir la totalité de la collection dans l'outil (nécessaire pour calculer le taux de rotation également)
    
    - Dashboard par domaine d'acquisition sans les facettes: imposer un scénario et ne pas laisser la possibilité aux gens d'explorer autre chose (ie sur mesure et très formalisé)
    - P// à une Bufr, est-ce les étudiants de l'UFR qui empruntent dans cette Bufr => sur les exemplaires "multisites"
    - Etude par population disciplinaire
    - Savoir quand tous les exemplaires sont sortis / Rupture de stock
    - Identifier les ouvrages en version papier et électronique
    - Etude sur le renouvellement
    - Durée moyenne d'emprunt / étude des retards
    
    Classement des scénarios en fonction de facile/pas facile et faisable maintenant/faisable plus tard
    - Dashboard acquéreur et dashboard lecteur (recommandation)
    
    DASHBOARD LECTEUR
    
    Soit un dashboard profilé à partir d'une authentification ou d'un choix
    Doc les plus empruntés
    Revues les plus prêtées
    Auteurs les plus empruntés
    Interdisciplinarité des titres
    

    POINT SUR DASHBOARD USAGERS
    
    Titres les plus empruntés [data OK] [LISTE]
    Auteurs les plus empruntés [data OK] [LISTE]
    En f° du code étape
    Filtre contextuel: récupération du code étape de l'utilisateur courant pour l'injecter
    Cartographie en fonction d'une discipline/ groupe utilisateur ayant les mêmes pratiques [identifiants nécessaires] [GRAP]
     Voir Foucault vs Deleuze sous Géphi
    Documents connexes [identifiants nécessaires] [LISTE]
    Stats par auteurs et titres [data OK] [LISTE]
    
    POINT SUR DASHBOARD ACQUEREURS
    Top prêts par collection (avec nombre d'exemplaires) [cotes modifiées nécessaires] [LISTE]
    Partition par niveau et discipline [Data OK] [PIE]
    Docs empruntés de plus de 10 ans (date de publi et date de création) [LISTE]
    Nouveautés >1 an date de création/ avoir le nombre de prêt (pourcentage) sur la même période [BAR]
    Age de la collection par segment
    Exemplaire unique emprunté plus de 10 fois [LISTE]
    Type de prêts par niveau et UFR [PIE]
    
    KIBANA
    Metrics
    Comment on quantifie (count, sum ...]?
    Filtres (barre search)
    Si travail sur un champ "nom du champ:élément recherché"
    
    Bucket (critère)
    Split slice

Livrable pour demain soir
Accompagnement à la lecture pour les visualisations (quelques points d'ancrage)
Structurer davantage le rôle de chacun au sein du groupe
Dans la restitution dire que c'est quelque chose qui peut être reproduit assez simplement dans d'autres établissements 
Aspect dynamique de Kibana.
La limite: il faut connaître les données et bien les connaître 

RESTITUTION

TABLEAU

Groupe 1: Données des Ponts (publications des chercheurs)
Préparation du rendu: carte qui permet de filtrer par pays sur les collaborations
+ Dashboard par auteur

Groupe 2: Google Analytics sur site web
Voir ce qu'on pouvait sortir d'autre
Reflexion dsur les imports et les variables (que choisir, quelles variables croiser)
1. Quels sont les sites qui renvoient vers le site de la BU de Paris 3 et quelles pages y renvoient
Quels sont ceux qui génèrent le plus de visites et ceux qui génèrent les visites les plus longues sur un même graph
2. Termes de requête sur les moteurs de recherche
3. Y a t il un effet saisonnier (dates d'examens) sur la fréquentation du site et sur quelles pages
Difficultés car Google Analytics croise déjà des données dc difficultés lorsqu'on veut croiser autre chose. Autre pb lié à certains libellés abscons 

Groupe 3: données de la poldoc de la Bulac (données sur les acquisitions papiers)
Dashboard pour la poldoc.
Plusieurs tableaux.
Avec des hiérarchies  + possibilité d'intégrer une table de correspondances.
Pour la communication => faire une carte pour renvoyer vers les nouveautés de la zone.


OMNISCOPE

Données de Science Po

Dasboard: par segment de lecteur: quels livres empruntés et quelles consultations de base de données.
Fichiers de départ: tableaux excel (bib et scol et rh) Mise en rapport des 3 fichiers via Omniscope (possibilité de fusion/tri/suppression)
Plusieurs choix de représentation (courbes, pie ...) + facettes


PREVU

Groupe 1: Kibana

Groupe 2: Préparation du rapport d'activité à destination de la gouvernance (maquette)
Zones de commentaires à remplir
Répartition par niveau et par mois/emprunts par UFR

21/06/2017

Documentation du travail de la veille
Matin: 1 groupe sur la description des données nécessaires (dans un tableau)
           1 groupe sur les visualisations: quel objectif? quelle visualisation choisie? quelles données nécessaires?
Ap-midi: sandbox

Destinataire de la doc: permettre à d'autres étab de reproduire ce qui a été. Plutôt dans un optique "guidelines": que chaque BU puisse s'appuyer sur ce socle pour reproduire qqchose de similaire
Description front-office/documentation back-office
