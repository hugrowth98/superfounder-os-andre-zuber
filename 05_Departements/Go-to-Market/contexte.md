# contexte.md : comment vous prospectez

> Le profil de prospection. `02_Contexte/` dit qui vous êtes, ce que vous vendez, qui vous visez et comment vous parlez : ce fichier ne le recopie pas, il le traduit en critères de prospection (scoring, personas par taille, signaux, canaux, garde-fous). Le niveau opérationnel (décisionnaires par taille, requêtes booléennes, mots-clés d'exclusion) vit dans `Ciblage/`. Tous les skills du module GTM lisent ce fichier avant d'agir ; aucun ne contient de donnée sur vous. Rempli par `installer-gtm` ("Installe ma prospection"), une question à la fois. Pour changer une chose : modifier la ligne. Tant qu'il reste un crochet `[...]` dans les sections 2 et 3, l'OS n'est pas installé. Les exemples en commentaire `<!-- ex : ... -->` ne sont pas des valeurs par défaut : un champ inconnu reste vide, jamais inventé.

## 1. Offre et preuves

Source : `02_Contexte/Offer-Positioning.md` (rempli par le second cerveau). Les champs ci-dessous ne servent que si ce fichier est vide ; sinon ils restent vides, on ne recopie pas.

- Ce que vous vendez, en une phrase dite à l'oral : "J'aide les dirigeants de PME industrielles à réduire ce dont leur entreprise dépend trop : un gros client, un délai de paiement, eux-mêmes." (Recommandation, à dire avec vos mots)
- Le problème que ça règle, dans les mots du client : "Je reste joignable. Je ne lâche jamais vraiment." (post LinkedIn du 2026-06-17)
- Format et prix : première mission de 2 à 3 mois en immersion, l'Analyse prédictive (https://dare-done.com/etre-accompagne). [à valider : prix ?]
- Preuve 1 (client, résultat, chiffre) : cas du réseau, anonyme : une entreprise de maintenance industrielle, rentabilité multipliée par dix, chiffre d'affaires en hausse de 50 %, grand compte conservé (https://dare-done.com/le-piege-du-grand-compte-quand-votre-meilleur-client-devient-votre-pire-risque)
- Preuve 2 et preuve 3 : 18 ans à la tête de PME (profil LinkedIn) / [à valider : une mission à vous, avec un chiffre ?]
- Ce que vous ne faites pas (pour couper court en appel) : de la vente de journées de conseil, d'après le site du réseau. [à valider : quoi d'autre ?]

## 2. Client idéal (ICP) en 3 couches, scoring sur 100

Source pour la cible : `02_Contexte/Clients-Problems-and-Messages.md` (secteurs, tailles, postes, problèmes dans leurs mots). Ici, sa traduction en grille de points : c'est cette grille que `qualifier-liste` applique.

Le score sert à trier : un compte sous le seuil est écarté, un compte entre deux est appelé en dernier. Les pondérations par défaut (40 / 20 / 40) se modifient ici. `qualifier_liste` applique ce barème et écrit `score_icp` et `tier`.

### Couche 1 : firmographique (40 points par défaut)

| Critère | Valeur cible | Points si exact | Points si adjacent | Sinon |
|---|---|---|---|---|
| Secteur | industrie de sous-traitance : usinage, tôlerie, chaudronnerie, câblage, électronique, plasturgie. Adjacent : maintenance, contrôle, services techniques aux entreprises | 15 | 7 | 0 |
| Effectif | 20 à 49 salariés. Adjacent : 10 à 19 | 10 | 5 | 0 |
| Zone géographique | Île-de-France. Adjacent : Normandie, Centre-Val de Loire, Hauts-de-France | 8 | 4 | 0 |
| Stade ou chiffre d'affaires | 3 à 10 M€. Adjacent : 1 à 3 M€ | 7 | 3 | 0 |

### Couche 2 : technographique (0 point, sans objet)

| Critère | Valeur cible | Points si présent | Neutre | Sinon |
|---|---|---|---|---|
| Outil ou stack qui rend votre offre pertinente | aucun : l'offre ne dépend pas d'un outil. Couche à 0, ses 20 points passent sur la couche 3 | 0 | 0 | 0 |
| Outil concurrent en place | sans objet | 0 | 0 | 0 |

Adjacent = un cran à côté de la cible. Détection par `detecter_techno`. Si votre offre ne dépend d'aucun outil, mettre cette couche à 0 et redistribuer ses 20 points sur les couches 1 et 3.

### Couche 3 : comportementale (60 points)

| Critère | Points |
|---|---|
| Signal prioritaire n°1 de la section 4, dans sa fenêtre | 25 |
| Signal prioritaire n°2 à n°5, daté de moins de 60 jours | 15 |
| Deux signaux ou plus qui s'empilent | 10 |
| Engagement direct avec vous (relation connue, commentaire, ancienne collaboration) | 10 |

### Tiers (modifiables)

| Tier | Score | Ce qu'on en fait |
|---|---|---|
| A | 75 à 100 | contact cette semaine, message écrit à la main, téléphone en priorité |
| B | 55 à 74 | séquence multicanal standard |
| C | 35 à 54 | nurturing, pas de téléphone |
| D | sous 35 | exclu, colonne `exclu = oui` |

### Exclusions (jamais dans une liste, quel que soit le score)

- B2C : exclure les entreprises qui vendent surtout aux particuliers. Garder celles qui ont une clientèle mixte, à qualifier à la main
- Concurrents (nommer) : consultants et réseaux d'accompagnement de dirigeants (Rivalis, autres consultants Dare Done)
- Secteurs exclus : conseil, coaching, management de transition, restauration, commerce de détail
- Tailles exclues, autres : moins de 10 salariés, plus de 50, filiales de groupe, procédure collective en cours

## 3. Personas : ATL, BTL et comité d'achat

Source pour qui ils sont : `02_Contexte/Clients-Problems-and-Messages.md`. Ici, le résumé en dix lignes ; le détail par tranche d'effectif dans `Ciblage/decisionnaires-par-taille.md`. ATL (above the line) : la personne qui signe et porte le résultat. BTL (below the line) : celle qui vit le problème tous les jours et devient votre champion. On contacte les deux, avec un angle différent. `trouver_personnes` cherche ces titres ; `cold-email` et `cold-call` adaptent le message.

### ATL : le décideur

- Titres à chercher : président, gérant, PDG, directeur général
- Ce qui l'empêche de dormir : un client qui pèse trop lourd, un paiement qui n'arrive pas
- Ce qu'il mesure : le solde du compte, la marge, le carnet de commandes
- Angle d'approche : une scène vécue par vous, puis une question fermée. Jamais la méthode ni le nom des offres
- Canal qui marche le mieux : téléphone avant 9h ou après 17h (Recommandation, à tester)

### BTL : celui qui vit le problème

- Titres à chercher : aucun en premier contact : dans une PME de cette taille, le dirigeant décide et vit le problème. Le responsable de production et la personne qui tient la comptabilité se rencontrent pendant la mission
- Ce qu'il vit au quotidien : des urgences client et des décisions qui attendent le patron
- Ce qu'il mesure : les délais de livraison et les retards de paiement
- Angle d'approche : par le dirigeant, une fois la discussion ouverte
- Canal qui marche le mieux : rencontre sur site

### Comité d'achat chez vos clients

| Rôle | Qui c'est chez vos clients (titre) | Ce qu'il attend de vous | Poids dans la décision |
|---|---|---|---|
| Champion et décideur économique | président ou gérant | quelqu'un qui a tenu sa place et qui agit | décisif |
| Utilisateur (vit le résultat) | responsable de production, comptable | moins d'urgences | faible |
| Évaluateur | expert-comptable | des chiffres justes et un périmètre clair | fort |
| Bloqueur possible | associé ou membre de la famille au capital | ne pas découvrir la mission après coup | à surveiller |

Dans une TPE, décideur et champion sont souvent la même personne : ne remplir que les lignes qui existent vraiment.

## 4. Les 5 signaux prioritaires

Un signal dit "c'est le bon moment". Choisir cinq signaux parmi ces dix, les classer, dire pourquoi chacun compte pour votre offre. `detecter-signaux` ne surveille que ceux-là. Les trois derniers (visite de profil, abonnés de la page, a publié) demandent Sales Navigator et coûtent le prix de l'abonnement : ce sont les moins chers à mettre en place.

| Signal | Ce que c'est | Fenêtre utile | Verbe |
|---|---|---|---|
| Changement de poste | un décideur arrive dans une nouvelle fonction | jours 14 à 45 (pic), jusqu'à 90 | detecter_signal |
| Levée de fonds | budget neuf, plan de croissance | semaines 2 à 4 (pic), jusqu'à 8 ; Série C et plus : semaines 5 à 12 | detecter_signal |
| Recrutement | une offre ouverte sur un poste lié à votre offre | jours 14 à 30 après publication, frais 60 jours | scraper_offres_emploi |
| Événement | salon, conférence, webinaire, live où votre cible est | 7 jours avant à 7 jours après | scraper_engagement |
| Techno | adopte ou abandonne un outil lié à votre offre | jours 0 à 30 (pic), frais 60 jours | detecter_techno |
| Engagement contenu | like, commentaire sur votre sujet | jours 0 à 7 (pic), frais 30 jours | scraper_engagement |
| Concurrents | engagement sur leurs posts (7 jours), avis négatif (60 jours), client identifié (permanent), pub active (tant qu'elle tourne) | selon le cas | scraper_engagement, scraper_pubs, detecter_techno |
| Visite de profil | quelqu'un de votre cible a consulté votre profil LinkedIn | jours 0 à 7 après la détection, frais 30 jours | construire_requete_salesnav, trouver_personnes |
| Abonnés de la page | quelqu'un de votre cible suit votre page entreprise | jours 0 à 2 pour un nouvel abonné | construire_requete_salesnav, trouver_personnes |
| A publié | quelqu'un de votre cible a publié sur LinkedIn ce mois-ci : joignable, et son post donne l'accroche | jours 0 à 7 après le post | construire_requete_salesnav, trouver_personnes |

| Rang | Signal choisi | Pourquoi il compte pour cette offre | Fraîcheur max |
|---|---|---|---|
| 1 | Clôture des comptes et rendez-vous de bilan (hors liste, suivi dans Pappers) | il a ses chiffres devant lui et des questions | mi-janvier à fin mars |
| 2 | Donneur d'ordres en difficulté (hors liste, BODACC et presse) | la dépendance devient concrète | 14 jours |
| 3 | Recrutement d'un premier cadre | il essaie de lâcher une partie de son travail | 60 jours |
| 4 | Engagement contenu sur la trésorerie, la transmission ou la solitude | il a pris la parole sur le sujet | 30 jours |
| 5 | Changement de poste : reprise récente de l'entreprise | le repreneur découvre les dépendances laissées par le cédant | 3 à 6 mois après la reprise |

## 5. Canaux et volumes

Les plafonds absolus sont dans `05_Departements/Go-to-Market/GARDE-FOUS.md`, le choix technique (LinkedIn via Unipile ou Lemlist) dans `05_Departements/Go-to-Market/OUTILS.md`. Ici, ce que vous voulez faire chaque semaine.

| Canal | Actif | Volume par semaine | Rôle dans la séquence |
|---|---|---|---|
| LinkedIn (invitations et messages) | oui | 15 | premier contact, dernier rappel avant appel |
| Email | oui | 15 | argument, preuve, relance |
| Téléphone | oui | 2 sessions d'1 h | conversion, réservé aux tiers A et B |

- Nouveaux prospects entrés en séquence par semaine : 15 (Recommandation, tenable seul)
- Rendez-vous visés par semaine : [à valider : combien ?]
- Séquence de référence, multicanal : LinkedIn J0, email J+2, email J+5, LinkedIn J+7, téléphone J+9 à J+12 (détail dans `10_Skills/cold-call/ressources/sequence-multicanal.md`). Email seul : 3 emails au plus (J0, J+3, J+10). Jamais plus de 3 relances après silence, tous canaux confondus. Variante voulue : téléphone dès J+2, voir les campagnes du [GTM Brain](GTM-Brain/GTM-Brain.md)
- Jours et heures d'envoi : mardi à jeudi. Appels avant 9h ou après 17h

## 6. Voix

Source : `02_Contexte/Tone-and-Voice.md` et `01_About-Me/anti-ai-voice.md`. Ici, seulement ce qui est propre à la prospection.

- Tutoiement ou vouvoiement en prospection : vouvoiement
- Longueur d'un premier message : moins de 300 caractères en invitation, 80 à 120 mots par email
- Trois expressions à vous, qu'on entend quand vous parlez : "Je reconnais ce réflexe", "le nez dedans", "plus tard" (posts LinkedIn de juin et juillet 2026)
- Mots et tournures interdits : "développement vertueux", "haut niveau", "accompagnement sur mesure", "je me permets"
- Signature d'email (nom, fonction, une ligne de preuve) : André Zuber, Dare Done. 18 ans à la tête de PME.

## 7. Garde-fous propres à vous

Les règles générales sont dans `05_Departements/Go-to-Market/GARDE-FOUS.md`. Ici, ce qui ne s'applique qu'à vous. Une ligne vide vaut mieux qu'une ligne fausse.

- Clients actuels et passés à ne jamais contacter (domaines ou entreprises) : [à valider : lesquels ?]
- Partenaires, apporteurs d'affaires, investisseurs : les autres consultants du réseau Dare Done. [à valider : qui d'autre ?]
- Listes ou fichiers à croiser avant tout envoi (chemin) : [ ] <!-- ex : 05_Departements/Go-to-Market/Listes-prospection/ne_plus_contacter.csv -->
- Zones ou pays exclus : hors France. [à valider : territoires réservés à d'autres consultants du réseau ?]
- Limite de volume plus basse que le défaut : [ ] <!-- ex : 15 invitations par jour, compte LinkedIn récent -->
- Sujets, angles ou mots à ne jamais utiliser en message : "voulez-vous vendre ?", tout résultat promis, un cas du réseau présenté comme le vôtre
- Qui valide avant envoi si ce n'est pas vous : vous seul

## 8. Précisions libres

Ce qui ne rentre pas au-dessus et que Claude doit savoir avant d'agir : saisonnalité, événement à venir, campagne en cours ailleurs, compte LinkedIn qui sort d'une restriction, changement d'offre prévu.

- Haute saison de janvier à avril, autour de la clôture des comptes. Creux en août.

Rempli le : 2026-12-22. Dernière revue : 2026-12-22. À relire à chaque changement d'offre, de cible ou de canal.
