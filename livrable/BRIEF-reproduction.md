# Agence privée — dossier de reproduction du produit

> À donner tel quel à une IA de développement. Il décrit **le produit tel qu'il existe aujourd'hui** dans le prototype (fichier `agence-privee-prototype.html`, joint). Tout ce qui est marqué **[HYPOTHÈSE]** a été inventé pour la démonstration et doit être validé par le métier. Toutes les données sont fictives.

## 0. Consigne à l'IA

Reproduis cette application bancaire privée, **mobile d'abord + web**, en respectant le modèle de données, les parcours, les règles et le design ci-dessous. Si le fichier `agence-privee-prototype.html` est fourni, il fait foi pour tout détail non précisé ici (c'est une application d'un seul fichier, JavaScript sans framework). Ne rends pas de maquette statique : les parcours doivent être cliquables de bout en bout. Pose-moi tes questions avant de choisir une pile technique ; sinon, reste sur HTML/CSS/JS sans dépendance.

Ordre de réalisation conseillé : 1) données et état global, 2) coque (en-tête, barre d'onglets, rail web), 3) accueil à tuiles, 4) patrimoine et page compte, 5) virement, 6) bénéficiaires, 7) opérations et documents, 8) messagerie, 9) notifications, 10) recherche, 11) polish (transitions, appui long, export).

## 1. Produit et public

- **Produit :** espace client de banque privée (inspiration LCL / CIC / Indosuez, marque neutre « Agence privée »).
- **Utilisateur de démo :** Hélène Delcourt, cliente d'une **relation** « Delcourt » ; son conjoint Marc Delcourt est cosignataire de la holding.
- **Objectif :** challenger les wireframes d'un UX designer en montrant une version idéale cliquable. Développement réel prévu en janvier 2027.
- **Principes :** orienté **action** et **comptes** (le focus est mis sur les comptes, pas sur des tableaux de bord décoratifs) ; sobre (aucun look « IA », pas de cadres dorés) ; peu de clics ; **pas de défilement horizontal** ; animations légères et douces ; français partout ; tous les tableaux **filtrables et exportables (CSV)**.

## 2. Modèle de données

Hiérarchie : **relation › titulaire › compte › sous-comptes**.

| Titulaire | Type |
|---|---|
| HM Participations SAS | Holding (double signature pour les virements, [HYPOTHÈSE]) |
| Hélène Delcourt | Compte individuel |
| Hélène & Marc Delcourt | Compte joint |

Comptes (mode de gestion : **mandat**, **conseil** ou **libre**) :

| Compte | Titulaire | Mode | Sous-comptes de démo |
|---|---|---|---|
| Mandat Équilibré (HM-001 4471) | Holding | mandat | CAV EUR (découvert autorisé 200 000 €), CAV USD, dépôt money market 48 h, compte-titres (11 lignes), contrat de capitalisation, crédit immobilier (négatif) |
| Conseil Croissance (HD-014 2208) | Individuel | conseil | CAV EUR, CAV CHF, dépôt 48 h, compte-titres (11 lignes), assurance-vie |
| Gestion libre (HD-022 9135) | Individuel | libre | CAV EUR en découvert, PEA, compte-titres, PER, crédit immobilier |
| Gestion libre (HM-J07 6620) | Joint | libre | CAV EUR, dépôt 48 h, compte-titres, crédit immobilier |

Types de sous-compte : compte à vue (CAV, par devise), dépôt money market 48 h, compte-titres ordinaire, PEA, assurance-vie, capitalisation, PER, **crédit immobilier (ligne négative = capital restant dû, jauge de remboursement)**. Devises : EUR, USD, CHF, GBP ; taux de démo : 1 USD = 0,92 €, 1 CHF = 1,06 €, 1 GBP = 1,16 €.

Autres entités : positions (titres, ISIN, quantité, PRU, cours, performance), opérations (passées et à venir, générées de façon déterministe pour chaque sous-compte), documents (≈ 86 : relevés de compte et de portefeuille, avis d'opéré, avis de dividende, avis de change, attestations de paiement, rapports de gestion, relevés fiscaux, conditions tarifaires, conventions), bénéficiaires (7), virements favoris (4), conversations (4), opérations sur titres (OST, 4).

**Devise de consolidation :** choisie une fois pour tout l'écran (EUR par défaut). Une ligne convertie affiche **la valeur dans la devise de consolidation et la valeur d'origine**.

## 3. Coque et navigation

- **Mobile (cadre 390 px ; sous 520 px = plein écran) :** en-tête (titre, sélecteur de périmètre « Toute la relation / titulaire » + devise, **cloche de notifications**, recherche), contenu, **barre d'onglets : Accueil · Patrimoine · Virer (bouton central) · Opérations · Plus**. Messages, Documents, RIB, Favoris, Bénéficiaires, Réglages sont dans « Plus ».
- **Web (≥ 1000 px, cadre 1240 px) :** rail latéral (Accueil, Patrimoine, Virements, Opérations, Documents, Bénéficiaires, Messages, Réglages + bandeau « Votre banquier privé »), contenu en grille, volet de détail à droite.
- Le **périmètre** (toute la relation ou un titulaire) filtre tous les écrans.
- Transitions : glissement avant/arrière selon la profondeur, fondu latéral, feuilles basses qui montent, retour visuel au toucher ; désactivées si l'utilisateur demande moins de mouvement.
- Un mode de démo (bas de page) permet de forcer mobile / web (`?mode=`) ; il ne fait pas partie du produit.

## 4. Écrans et comportements

### 4.1 Accueil (tuiles)
- **Actions rapides** (4 emplacements + « Plus ») : Virer, Bénéficiaire, RIB, Change, Relevés, Favoris, Mon banquier, Opérations. L'utilisateur épingle jusqu'à 3 actions et les réordonne **par appui long puis glisser** ; le choix est mémorisé (stockage local).
- **Tuiles personnalisables :** ajouter, retirer, redimensionner (hauteur), réordonner par **appui long + glisser** avec animation légère de déplacement. Catalogue : Virements favoris, Crédits et autorisations, Situation des comptes, Top poids, Patrimoine, Propositions, Gestion, Liquidités, Échéances, Performance, Opérations, À venir, Documents, Signature, tuiles de favoris individuels.
- **Configuration minimale :** toute tuile peut descendre à **2 lignes** (titre + valeur clé, puis une ligne de contexte, tuile entièrement cliquable vers sa section) ; chaque tuile se réduit individuellement en mode personnalisation (boutons de hauteur ou poignée).
- Une tuile liste a un **plafond de lignes lié à sa hauteur**, puis un lien « Voir tout » vers sa section. Aucun lien « Aller à » superflu.
- Carte d'action pleine en tête quand une signature est en attente (« 1 virement attend votre signature »).

### 4.2 Patrimoine
- Synthèse en haut : net, évolution (courbe lissée, amplitude réaliste), indicateurs de concentration, **liste des comptes** en premier (focus action).
- **Répartition des actifs** : un bloc, trois regroupements (titre / devise / zone), puis sept critères pour l'analyse (titre, classe d'actifs, devise, zone, titulaire, mode de gestion, enveloppe). Donuts et treemap « carré » animés avec douceur ; montants en ligne dans les listes, pourcentages dans les graphiques.
- **Analyse globale** + filtres/tri avancés sur le patrimoine. Pas de filtre/tri/regroupement redondants dans l'en-tête.
- **Fiche titre** (clic sur une valeur) : cotation en chandeliers ou ligne, moyenne mobile, volumes, lecture au survol/doigt, actualités, répartition du titre entre titulaires et comptes, signalétique (ISIN, place, risque). [Cours, actualités, ISIN, PRU : simulés.]

### 4.3 Compte et sous-compte
- En-tête de compte avec tag court de mode de gestion (pas d'encart explicatif), fil d'Ariane Relation › Titulaire › Compte › Sous-compte. Comptes cliquables et repliables, comptes-titres repliés par défaut, catégories bien segmentées visuellement. Cartes de sous-comptes entièrement cliquables.
- **Onglets : Titres · Opérations · Analyse** (pas de longue page à défiler). Tableau des titres : nom, quantité, prix d'achat, prix courant, montant, performance ; **colonnes triables au clic sur l'en-tête, tri par défaut A–Z sur le nom** ; titres rangés par enveloppe ; cliquer une enveloppe ouvre son onglet dédié (pas de dépliage).
- Opérations toujours disponibles sur un compte comme sur un sous-compte. **Clic sur une opération :** détail complet ; si c'est un virement sortant : **« Refaire ce virement »** (préremplit tout sauf le montant), **attestation de paiement (PDF)**, partage.
- **Virer, RIB et Opérations vivent sur le sous-compte, pas sur le compte** : la page compte ne propose que « Écrire à mon banquier à propos de ce compte » (les opérations de tous les sous-comptes restent dans son onglet Opérations) ; ni la liste Patrimoine ni la tuile d'accueil « Situation des comptes » n'ont de bouton Virer par compte.
- Actions du compte à vue sur une ligne dense : **Virer · RIB · Écrire**. Les autres types de sous-compte n'ont qu'« Écrire » (le dépôt a « Transférer », non implémenté).
- **Autorisation de découvert :** jauge « utilisé / accordé » sous le CAV ; disponible = solde + autorisation. **Crédit :** ligne négative + jauge de remboursement. Pas de ligne « crédit » en haut du récap (déjà un sous-compte).
- Graphiques de performance et de répartition aussi sur chaque page sous-compte. OST : tag « OST » sur la ligne concernée et bandeau (type, conditions, date limite, bouton « Répondre » non fonctionnel).

### 4.4 Virement (parcours en 5 étapes)
1. **Depuis quel compte ?** Toucher un compte valide l'étape (pas de bouton « Continuer »). Lancé depuis un compte, celui-ci est préchoisi et on saute à l'étape 2 (modifiable). Au-dessus : quatre tuiles discrètes **Favoris · Bénéficiaires · Récurrents · Historique** (compteurs, listes déroulantes inline) qui préremplissent le virement (le montant est toujours à ressaisir, sauf favori).
2. **Vers où ?** Onglets Mes comptes / Autre titulaire (motif obligatoire, valeur J+1, contrôle conformité) / Bénéficiaire (liste + « Ajouter un bénéficiaire »).
3. **Montant :** clavier numérique ; si une conversion est en jeu, afficher **parité, taux appliqué, montant reçu et frais de change** (marge [HYPOTHÈSE] 0,30 % ; frais international 18 € [HYPOTHÈSE]). Contrôle du disponible (découvert inclus).
4. **Quand ?** Classique (aujourd'hui entre ses comptes, sinon J+1) · **Instantané** (bénéficiaire SEPA, euros vers euros, **possible avec plusieurs signatures** : crédit en moins de 10 secondes dès la dernière signature ; indisponible hors €/€, hors zone SEPA et, [HYPOTHÈSE], pour un premier virement vers un nouveau bénéficiaire ; jusqu'au plafond personnel) · **Différé** (date) · **Récurrent** (fréquence hebdo/mensuel/trimestriel/annuel, date de début, fin : aucune / nombre d'échéances / date).
5. **Récapitulatif APRÈS le choix du mode**, avec **VOP** (Vérification du bénéficiaire) : « Correspondance complète / partielle / pas de correspondance / non disponible » (simulé par normalisation des noms). Motif, référence, confirmation biométrique (Face ID sur mobile, carte Digipass sur web).
- **Fin de parcours :** confirmation, **attestation de paiement (PDF, partage système ou téléchargement)**, « Enregistrer en favori » (bouton à bascule : un second clic retire le favori), « Nouveau virement ». Un virement de holding part en **attente de signature** (2 signataires) [HYPOTHÈSE].
- **Plafond instantané :** réglable de 0 à **500 000 €** dans Réglages (défaut 100 000 € [HYPOTHÈSE]) ; petit lien discret + icône « i » dans le parcours qui y mène et revient.
- **Appui long** sur « Virer » (barre du bas) ou « Virements » (rail web, ou clic droit) : feuille « Nouveau virement » + 4 favoris.
- Premier virement vers un nouveau bénéficiaire : valeur J+1 [HYPOTHÈSE].

### 4.5 Bénéficiaires
Liste avec périmètre d'usage (tous les titulaires ou certains), bouton « Virer » par ligne, tableau filtrable/exportable. **Ajout rapide : un seul écran**, nom, IBAN (clé de contrôle vérifiée à la saisie), surnom facultatif — pas de distinction personne physique / morale ; confirmation biométrique ; nouveau bénéficiaire « en attente de validation ».

### 4.6 RIB
Action rapide : liste de tous les comptes filtrée par le contexte (titulaire choisi ou compte consulté) ; un seul compte = RIB direct ; PDF, copie de l'IBAN, partage système.

### 4.7 Opérations, documents, favoris
- **Opérations :** onglets Passées / À venir, pagination par 8 puis « Afficher plus », filtre, export CSV.
- **Documents (GED) :** filtrables par métadonnées (type, titulaire, année, compte, non lus), recherche, export ; ouverture, partage.
- **Virements favoris :** modèles (nom, compte débité, destination, montant éventuel, motif, référence) ; un favori préremplit le virement et ouvre le récapitulatif (on confirme toujours) ; **modifiable** (feuille : compte, destination, nom, montant vide = libre, motif, référence) ; **réordonnable** (↑ ↓), les 4 premiers alimentent le menu d'appui long de « Virer » ; épinglable sur l'accueil comme tuile ; suppression ; liste filtrable et exportable.

### 4.8 Messagerie
Liste de conversations (banquier privé, service virements, gérant, conformité), point doré = non lu, chip de contexte (titulaire/compte) qui ouvre le compte ; conversation, réponse, nouveau message avec destinataire et contexte préremplis quand on écrit depuis un compte ; pièces jointes. Mobile : accessible par « Plus » (badge non lus) ; web : rail.

### 4.9 Notifications (cloche en haut à droite)
Feuille (mobile) / volet (web) : non-lues d'abord puis 4 récentes lues, filtre par type, « Tout marquer comme lu », état mémorisé. Types et destinations :
- **Message** → la conversation ; **Document** → GED filtrée sur le document ; **Argent reçu** (virement, dividende, coupon) → détail de l'opération ; **OST** → onglet Titres du compte concerné, filtré sur la valeur, avec bandeau ; **Signature** → écran de signature.
- Chaque notification a un lien **« Voir le compte · … »** **par compte concerné** (plusieurs comptes → plusieurs liens, aucun choisi d'office ; la ligne n'ouvre alors rien d'elle-même pour une OST multi-comptes).

### 4.10 Recherche
Barre en tête de chaque écran (raccourci `/` ou ⌘K sur web). Retrouve comptes, titres, opérations, documents, bénéficiaires, messages, écrans, favoris, **par le sens** (« impôts » trouve le relevé fiscal). Implémentation : hachage de caractères (1 024 dimensions) + groupes de concepts synonymes + idf, score hybride ; **option** : vrai modèle d'embeddings dans le navigateur (`@xenova/transformers` 2.17.2, chargé à la demande). Suggestions et recherches récentes mémorisées.

### 4.11 Réglages
Plafond instantané (curseur + raccourcis), confirmation biométrique/Digipass, retour direct au virement si on vient de là.

### 4.12 Live et replays (menu « Plus », rail web)
Espace vidéo de la banque : **lecteur** en tête (lecture/pause, barre de progression, temps, vitesse 1× / 1,25× / 1,5× / 2× pour les replays ; en direct : pastille « Direct », nombre de spectateurs, pas de curseur), carte « En direct » quand un live est en cours, **replays filtrables par thème** (marchés, crypto-actifs, transmission, fiscalité, immobilier), prochain rendez-vous avec rappel. Dans le prototype, la lecture est **simulée** (pas de flux vidéo) : à brancher sur la plateforme vidéo de la banque (HLS pour le direct, fichiers pour les replays).

### 4.13 Bandeau marketing
Emplacement réservé au marketing (contenu, visuel, lien, dates de campagne ; fermable sur web uniquement, pas de croix sur mobile), inséré **dans la grille de l'accueil après 4 lignes de tuiles personnalisables** (mobile ; ~6 colonnes-tuiles sur web). Exemple de démonstration : replay « Crypto-actifs : quelle place dans un patrimoine privé ? ».

### 4.14 « À faire » (tuile d'accueil) et valeur ajoutée mandat
- **Tuile « À faire · n »** : toutes les actions attendues (signature de virement, arbitrages à valider, OST à répondre, échéance de dépôt, pièces à fournir), triées par échéance, avec échéance et bouton d'action par ligne ; urgentes (≤ 3 jours) mises en évidence ; le nombre de lignes suit la hauteur de la tuile et « Voir les n actions » ouvre la liste complète (scalable).
- **Benchmark** : sous-onglet « Performance | Benchmark » (ou « Évolution | Benchmark ») sur chaque graphique de performance portant des titres (Patrimoine, comptes et sous-comptes titres) : courbes en base 100 de mon portefeuille contre les formules mandat (Prudent, Équilibré, Dynamique, Actions Monde) et les indices (S&P 500/SPY, MSCI World, CAC 40, Euro Stoxx 50, Nasdaq 100), sélection par pastilles, périodes 1 mois à 5 ans, légende avec la performance de chaque courbe, pas de grand tableau ; **survol (souris) ou appui long (tactile) sur une pastille ou une ligne de légende : la courbe correspondante est mise en évidence, les autres s'estompent** ; données simulées [HYPOTHÈSE].
- **Compte en gestion libre détenant des titres** : pas de carte dédiée (elle doublonnait le Benchmark) ; un **bloc discret et indépendant sous la carte de performance** (cadre en pointillés, libellé « Notre offre de gestion · simulation », mini-courbe et performance de la formule mandat adaptée à la part d'actions, en couleur neutre pour ne pas être confondue avec la performance du portefeuille consulté, « En savoir plus » → message prérempli au banquier, **retour au compte après envoi ou retour**). Réservé aux comptes et sous-comptes **en gestion libre** (ni conseil, ni mandat) et **jamais affiché dans le sous-onglet Benchmark**.
- **Performance** : le pourcentage est le chiffre principal de la carte (grand, coloré), la valorisation et le gain en euros passent en dessous.

### 4.15 Parcours complémentaires (règles données par le métier ; les valeurs chiffrées marquées [HYPOTHÈSE] sont à valider)
- **Change autonome** (action rapide « Change ») : entre comptes à vue **du même titulaire**, deux devises différentes. Le **cours est fixé la veille à 17 h pour toute la journée** (fixing) ; la **marge est incluse dans le taux** (0,30 % [HYPOTHÈSE]) et **détaillée** : cours de référence, marge, taux appliqué, montant débité, montant reçu, marge en montant, date de valeur (aujourd'hui). Deux sens de saisie (« Je vends » / « Je veux recevoir »), contrôle du disponible, récapitulatif puis confirmation biométrique ; **avis de change** ajouté aux documents ; holding : 2 signatures.
- **Répondre à une opération sur titres** : depuis le bandeau d'OST du compte-titres ou « À faire ». **Dividende optionnel** (numéraire ou actions, nombre d'actions obtenues et reliquat en espèces, décote 10 % [HYPOTHÈSE]) ; **augmentation de capital** (souscrire un nombre d'actions choisi avec montant débité, vendre les droits, ou laisser expirer avec avertissement ; 1 pour 8, décote 15 % [HYPOTHÈSE]) ; OST automatiques ou sans réponse : écran d'information. **La réponse est consultable et modifiable jusqu'à la date limite** (ensuite définitive) ; **holding : 2 signatures** (statut « en attente de la 2e signature ») ; **le message d'OST se replie une fois consulté** (ligne repliable avec son statut).
- **Valider les arbitrages du compte conseil** : une carte par proposition (alléger Nvidia à 8 %, renforcer l'obligataire) avec accepter / refuser, un récapitulatif (ordres acceptés, frais estimés 0,25 % [HYPOTHÈSE], validité), **une seule confirmation** ; la réponse part dans la conversation avec le banquier et la tâche disparaît de « À faire ».
- **Refuser une signature** : **motif obligatoire** (montant erroné, bénéficiaire inconnu ou suspect, virement non attendu, autre avec précision obligatoire), alerte fraude avec appel au banquier pour « suspect », notification au cosignataire et message du service virements ; le virement sort de « À faire ».
- **Modifier un virement programmé** (depuis le détail d'une opération à venir) : **modifier montant ou date** (jusqu'à la veille 17 h [HYPOTHÈSE] ; holding : nouvelle signature) et **suspendre / reprendre un virement récurrent**. Les virements différés et récurrents créés dans le parcours apparaissent dans « À venir ».
- **Pièces jointes de la messagerie** : fichier depuis l'appareil (PDF, JPG, PNG, HEIC, Word ; 10 Mo maximum [HYPOTHÈSE]) à la rédaction et en réponse ; **pièces reçues de la banque** ouvrables ; **lien avec la conformité** : sur la conversation « justificatif de domicile », carte de statut (à fournir → en vérification sous 48 h), dépôt direct, et la tâche passe de « À faire » à « en vérification ».
- **Poser une question sur un écran ou un document** : lien discret en bas de chaque écran (et bouton « Question » dans la visionneuse de document) ; **capture annotable** (stylo, cadre, trois couleurs, annuler) avec une remarque, envoyée comme message au banquier avec la capture en pièce jointe ; retour à l'écran d'origine. Le prototype fabrique la capture à partir de la page elle-même ; en production, utiliser la capture native de l'appareil. **Visionneuse de document** : aperçu avant téléchargement (Télécharger, Envoyer, Question).
- **Ajout de bénéficiaire par RIB ou QR code** : **dépôt d'un RIB** (PDF ou photo, mobile et web) avec lecture simulée du nom et de l'IBAN ; **scan d'un QR code SEPA/EPC (mobile uniquement)** avec la caméra de l'application (lecture réelle si l'appareil le permet, simulation sinon) ; champs préremplis **à vérifier** ; **vérification du nom (VOP) dès l'ajout** (complète, partielle ou absente avec confirmation explicite) avant la confirmation biométrique ; un QR contenant un montant le préremplit dans le virement qui suit.

### 4.16 Espaces dédiés, rendez-vous, notifications, rapport, profil, crédit
- **Espaces dédiés** (« comme si on changeait d'application ») : sélecteur d'espace discret en haut de l'accueil (pastille « Mon espace ▾ », bouton dans le rail sur web) et entrée « Changer d'espace » dans Plus. Chaque espace a son **identité visuelle** (palette) et sa **barre de navigation** propres, et un retour à « Mon espace ».
  - **Trading** (sombre, chiffres tabulaires) : **Positions et P&L** (valeur, performance du jour, plus-value latente, tableau filtrable et exportable, boutons Acheter / Vendre par ligne), **saisie d'ordre** (acheter / vendre, au marché, à cours limité, à seuil de déclenchement, validité jour / 31 déc. / jusqu'à annulation, estimation du montant et du courtage 0,35 % minimum 8 € [HYPOTHÈSE], contrôle des liquidités ou des titres détenus, récapitulatif puis confirmation biométrique ; holding : 2 signatures), **ordres en cours et historique** (modifier quantité ou prix, annuler, avis d'opéré).
  - **Mandats / espace mandataire** (graphite et violet) : fiche du mandant (Jean Delcourt, exemple) avec droits (consultation, virements jusqu'à 10 000 € par opération et 30 000 € par mois [HYPOTHÈSE], ordres de bourse, signature conjointe), plafond mensuel consommé, accès aux comptes, opérations, virements, ordres et **« À cosigner »**. Bandeau permanent « Vous agissez en tant que mandataire de … » ; **la performance n'est pas mise en avant** ; virement au-delà du plafond refusé, signature conjointe au-delà de 5 000 €. Les comptes mandatés ne comptent pas dans « Toute la relation ».
  - **Signal mandataire** : dans le sélecteur de titulaires, un titulaire sur lequel on est mandataire porte une petite mention discrète « Mandataire » ; le choisir ouvre l'espace Mandats.
- **Titulaire et compte affichés en premier** : étoile dans le sélecteur de titulaires et sur la page d'un compte, ou réglage dans le profil ; l'ordre est appliqué au sélecteur et aux tuiles d'accueil ; mémorisé.
- **Prise de rendez-vous** (action rapide « Rendez-vous », menu Plus) : en agence, en visioconférence, par téléphone (motif, banquier, jour, créneau de 30 min, jours ouvrés suivants) ou **rappel rapide** (dans l'heure, cet après-midi, demain matin) ; confirmation, **ajout à l'agenda (.ics)**, liste des rendez-vous avec annulation, notification.
- **Page Notifications** (cloche → « Toutes les notifications », menu Plus) : **historique** complet filtrable par type ; **préférences** par type et par canal (push, e-mail, SMS), « ne pas déranger » ; les signatures restent notifiées par push (obligatoire) ; mémorisé.
- **Rapport de gestion éditable au niveau portefeuille** (menu Plus, ou compte sous mandat) : période (trimestre, année, 12 mois, personnalisée), périmètre (relation, titulaire, compte), sections (synthèse, performance, répartition, mouvements, frais, commentaire du gérant), **comparaison à un benchmark**, **aperçu** puis PDF, envoi ou archivage dans les documents.
- **Profil client** (Plus → Profil et sécurité) : identité et rôles, coordonnées modifiables avec confirmation biométrique, préférences (langue, titulaire et compte affichés en premier, notifications), sécurité (biométrie, appareils connus), conformité (justificatif).
- **Crédit** (sous-compte crédit : Échéancier · Rembourser · Écrire) : **tableau d'amortissement** (capital, intérêts, capital restant dû par échéance, filtrable, exportable, paginé) et **remboursement anticipé partiel** (montant minimum 1 000, réduire la durée ou la mensualité, indemnité au plus 6 mois d'intérêts ou 3 % du capital [HYPOTHÈSE], intérêts économisés, nouvelle fin) envoyé au banquier ; la date de fin du crédit suit l'échéancier calculé.
- **Hors périmètre, décision du métier** : gestion de la carte bancaire (prestataire sans temps réel, pas d'intégration de son application) : non construite.

## 4bis. Principes d'épure et de stabilité (transverses)
- **L'écran ne saute pas** quand on touche un filtre, un onglet ou une pastille : l'élément touché reste à la même position à l'écran, et la vue garde au moins sa hauteur précédente le temps de la session sur cet écran (pas de défilement forcé quand une liste raccourcit).
- **Mobile : en-tête sobre** (titre, cloche, recherche) ; le périmètre et la devise passent sur une ligne discrète dessous, absente des parcours (virement, bénéficiaire, favoris, fiche titre, messages, réglages).
- **Aucun bouton « hors périmètre » visible** dans les listes ; pas d'action en double (« Virer » est sur la page du compte, pas sur chaque carte de sous-compte).
- **Patrimoine : pas de champ de filtre** tant que la relation reste petite (≤ 6 comptes) ; il apparaît au-delà ; export CSV en icône à côté de « Comptes ».
- **Export CSV : icône seule** à côté du filtre ; filtres de documents : une pastille.
- **Page sous-compte :** pas de répétition du titulaire / compte (le fil d'Ariane suffit) ; opérations sur titres résumées sur une ligne, dépliables (dépliées d'office quand on arrive depuis une notification d'OST).
- **Récapitulatif de virement :** la vérification du bénéficiaire n'apparaît qu'une fois (bloc dédié à l'étape finale).
- L'astuce « Maintenez une tuile pour la déplacer » disparaît dès la première réorganisation.
- **Fil d'Ariane masqué sur mobile** (le retour et le titre suffisent ; le titulaire figure sous le titre) mais **conservé pour les lecteurs d'écran** (`nav` avec libellé « Fil d'Ariane »). Visible sur web.

## 5. Tableaux (règle transverse)
Tout tableau a le **même composant** : filtre rapide, tri, **export CSV**. Les listes longues sont paginées (8 puis « Afficher plus » ; jamais de liste sans limite).

## 6. Design

- **Couleurs :** encre `#10282F` (principal), encre 2 `#1B3A43`, papier `#F2F5F4`, carte `#FFF`, trait `#D8DFDD`, texte `#1B2A2E`, discret `#667579`, laiton `#A8864F` (accent rare), mer `#2F7A6E`, grenat `#8C3A45` (alertes, négatifs).
- **Typo :** Newsreader (titres, gros montants, serif) + Hanken Grotesk (interface). Corps 14 px.
- **Composants :** cartes blanches arrondies sans ombre lourde, pastilles (chips), onglets segmentés, feuilles basses, jauges, points de statut (non lu = point laiton). Emphase **uniforme** entre comptes (même en-tête pour mandat / conseil / libre).
- **Mobile :** une décision par écran, bouton principal collé en bas, clavier natif pour les montants, **pas de défilement horizontal** (les actions multiples passent par un bandeau fixe + « Plus »).
- Graphiques en SVG/CSS pur, animations d'entrée douces limitées à une fenêtre courte après affichage.

## 7. Architecture technique du prototype

- Un seul fichier HTML ; état global `S` ; fonction `render()` qui reconstruit le contenu ; un seul gestionnaire de clics délégué sur `[data-act]` ; `go(écran)` pour naviguer ; rafraîchissement partiel des tableaux via `data-tf`.
- Mise en page par **container queries** sur le cadre (mobile < 720 px, web ≥ 720 px).
- Glisser-déposer par événements pointeur (appui long en tactile, animation FLIP) pour les tuiles, actions rapides et lignes de feuille.
- PDF générés à la main (attestations, RIB) ; partage via `navigator.share` avec repli en téléchargement.
- Persistance locale : actions rapides épinglées et ordre, notifications lues, recherches récentes, modèle neuronal activé.
- Pour une vraie livraison : remplacer les données simulées par une API, et rendre accessible chaque écran au clavier (le prototype l'est en partie : rôles ARIA, focus visible).

## 8. Hypothèses à faire valider

Plafond instantané 100 000 € par défaut (max 500 000 €) · marge de change 0,30 % · frais de virement international 18 € · double signature pour la holding · valeur J+1 au premier virement vers un nouveau bénéficiaire · VOP (noms « détenus » et seuils de correspondance) · OST, actualités, cours, ISIN, PRU, performances · instantané indisponible pour un premier virement vers un nouveau bénéficiaire · notifications calculées à partir des données (non push réel) · Digipass / biométrie simulés.

## 9. Limites connues du prototype
Pas de vrai back-end ni d'authentification ; « Transférer » depuis un dépôt, ordres de bourse, alertes de cours, renouvellement d'un dépôt à terme, passage d'ordre, rapport de gestion, profil et sécurité renvoient à « Hors périmètre de ce prototype » ; pas de page Notifications complète (historique, préférences par canal).

## 10. Questions ouvertes pour l'équipe (à challenger avec le designer)
Messages en onglet du bas ou dans « Plus » ? · « Transférer » du dépôt 48 h vers le CAV · ordres Acheter / Vendre · virements récurrents créés dans le parcours à lister dans « Récurrents » · choix des 4 favoris du menu appui long · préférences de notification par type et canal.
