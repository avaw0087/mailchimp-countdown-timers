# Compte à rebours Mailchimp : comment l'ajouter, quel outil choisir et quel forfait pour vos e-mails evergreen ? (gratuit jusqu'à 10 000 vues par mois)

Pour ajouter un compte à rebours dans un e-mail Mailchimp, il faut passer par un outil tiers : vous créez le minuteur chez un prestataire comme Sendtric, vous collez son code dans un bloc Code de l'éditeur Mailchimp, et chaque destinataire voit le décompte en direct à l'ouverture de l'e-mail. Sendtric propose une formule gratuite (10 000 vues par mois, sans carte bancaire) et ses minuteurs « démarrage à l'envoi », indispensables pour les automatisations, sont réservés aux formules Power et Enterprise, à partir de 62,50 $ par mois.

> **Le choix rapide.** Vous envoyez des campagnes classiques avec une échéance commune (vente flash, fin de soldes, date limite d'inscription) ? La formule gratuite de Sendtric suffit, elle gère les dates fixes sans rien payer. Vous lancez des Customer Journeys où chaque destinataire a sa propre échéance ? Il vous faut la formule Power (62,50 $/mois, facturation annuelle). 👉 [Voir les forfaits Sendtric et créer un compte gratuit](https://sendtric.com/?via=794S6q)

## Comment fonctionne un compte à rebours dans un e-mail Mailchimp

Un minuteur dans un e-mail est un élément visuel dynamique qui affiche le temps restant jusqu'à une échéance précise. À la différence d'une image statique, il se met à jour en temps réel : quand un abonné ouvre l'e-mail, son client de messagerie demande l'image au serveur de l'outil de minuteur, le serveur calcule le temps restant à cet instant et renvoie un GIF animé à jour. Aucun JavaScript n'est nécessaire, ce qui explique que ça fonctionne dans Gmail, Outlook, Apple Mail et sur mobile.

Mailchimp lui-même ne fournit pas ce composant. Dans son propre guide d'intégration Mailchimp, Sendtric classe le support natif des minuteurs à « Non » (date fixe, démarrage à l'ouverture, démarrage à l'envoi, evergreen : tout à « No » côté Mailchimp natif). Certains concurrents évoquent un bloc de compte à rebours basique intégré à Mailchimp, limité aux dates fixes, sans evergreen ni personnalisation du design ; qu'on le prenne ou non, le constat est le même pour qui veut aller plus loin : il faut un outil dédié.

Côté Mailchimp, la ressource officielle sur les minuteurs confirme l'intérêt de la manoeuvre : l'urgence liée au FOMO (la peur de manquer une bonne affaire) et à l'effet Zeigarnik (une tâche inachevée donne envie de la terminer) est présentée comme un levier de taux d'ouverture, de taux de clic et de finalisation de panier.

## Les trois types de minuteurs, et celui dont vous avez vraiment besoin

Tous les outils ne proposent pas les trois types suivants, et c'est là que se jouent le choix de l'outil et le choix du forfait.

**Date fixe.** Le minuteur décompte jusqu'à une date et une heure précises, identiques pour tous les destinataires. C'est le cas d'usage le plus courant : vente flash du week-end, fin d'une promotion saisonnière, clôture des inscriptions à un webinaire. Chez Sendtric, ce type ne demande aucun merge tag : on copie le code fourni et on le colle dans Mailchimp.

**Démarrage à l'ouverture (Start-on-Open).** Le décompte démarre au premier opening de l'e-mail par chaque destinataire, pour une durée fixée (48 heures, par exemple). Utile pour les relances de panier abandonné et les campagnes d'urgence générale. Sendtric propose une option « minuteurs uniques » : grâce au merge tag Mailchimp `*|UNIQID|*`, l'outil se souvient du minuteur de chaque abonné, si bien que s'il rouvre l'e-mail trois jours plus tard, le décompte continue là où il s'était arrêté au lieu de repartir de zéro.

**Démarrage à l'envoi (Start-on-Send).** Le décompte démarre au moment où Mailchimp envoie l'e-mail à chaque destinataire. C'est le format evergreen pour les automatisations : séquence de bienvenue avec « 15 % valables 48 h », relance de panier, essai gratuit avec deadline. Sendtric le gère en sélectionnant Mailchimp comme ESP dans son tableau de bord, puis en passant l'heure d'envoi via le merge tag `*|DATE:U|*`. Point important : dans la documentation officielle de Sendtric, ces minuteurs dynamiques sont réservés aux formules **Power et Enterprise**.

## Bloc Image ou bloc Code ? Ça dépend de l'outil

C'est un point de confusion fréquent, parce que les outils donnent des consignes différentes, et les deux ont raison dans leur cadre.

Sendtric fournit un extrait HTML à coller dans un **bloc Code** de l'éditeur Mailchimp. Ce code est en réalité une balise image pointant vers le serveur de Sendtric, comme dans l'exemple documenté par l'outil pour un minuteur de 24 heures après l'envoi :


<img src="http://gen.sendtric.com/countdown/xxxx?to=*|DATE:U|*+86400" style="display: block;" />


Le `+86400` correspond à 24 heures en secondes, et `*|DATE:U|*` est le tag d'heure d'envoi de Mailchimp. Pensez à passer en mode Aperçu dans Mailchimp pour vérifier l'heure de fin : l'aperçu de l'éditeur n'évalue pas ce tag en temps réel.

ClickTimer, de son côté, insiste lourdement sur le bloc Code (« PAS un bloc image »), parce que ses minuteurs s'appuient sur du HTML pour se mettre à jour. Tickvio, à l'inverse, indique qu'un bloc Image avec l'URL de l'image suffit pour la plupart des usages, le bloc Code offrant juste plus de contrôle sur la taille et le comportement responsive. La règle pratique : suivez la documentation de l'outil que vous utilisez, et faites toujours un envoi test avant la campagne.

## Sendtric : tous les forfaits et les prix actuels

Sendtric est une plateforme de personnalisation d'e-mails dont le produit historique est le compte à rebours ; elle propose aussi des images personnalisées par destinataire, des sondages en direct et de la météo dynamique. Voici l'ensemble des formules affichées sur sa page tarifaire (montants vérifiés en novembre 2026 ; les prix sont affichés par mois avec facturation annuelle, en dollars américains, et le montant exact s'affiche au paiement) :

| Formule | Vues de minuteur / mois | Prix affiché | Ce qu'elle débloque | Lien |
| --- | --- | --- | --- | --- |
| Free | 10 000 | 0 $, sans carte bancaire | Minuteurs à date fixe et démarrage à l'ouverture | [Essayer la formule Free](https://sendtric.com/?via=794S6q) |
| Micro | 150 000 | 8,25 $ / mois | Idem, volume supérieur | [Voir la formule Micro à 8,25 $](https://sendtric.com/?via=794S6q) |
| Standard | 1 000 000 | 35 $ / mois | Volume pour les grandes listes | [Voir la formule Standard à 35 $](https://sendtric.com/?via=794S6q) |
| Power | ~5 000 000 | 62,50 $ / mois | **Minuteurs dynamiques (démarrage à l'envoi)** | [Débloquer les minuteurs dynamiques avec Power](https://sendtric.com/?via=794S6q) |
| Enterprise | Sur devis | À partir de 185 $ / mois | Volume et accompagnement | [Consulter la formule Enterprise](https://sendtric.com/?via=794S6q) |

La vraie ligne de partage est entre Free/Micro et Power. Un minuteur à date fixe ou « démarrage à l'ouverture » fonctionne dès la formule gratuite ; dès que vous voulez qu'un décompte démarre à l'envoi de l'e-mail dans un parcours automatisé, vous êtes sur Power, soit 750 $ par an. À 10 000 vues par mois, la version gratuite couvre une liste d'environ 3 000 à 5 000 abonnés selon votre taux d'ouverture, et on peut y rester longtemps sans rien débourser.

## Evergreen et Customer Journeys : le mécanisme en pratique

Le principe d'un minuteur evergreen tient en une balise. Quand Sendtric connaît l'heure d'envoi (`*|DATE:U|*`), le serveur calcule l'échéance de chaque destinataire comme « heure d'envoi + durée choisie ». Chacun reçoit donc son propre compte à rebours de 24 ou 48 heures, même si Mailchimp étale les envois sur plusieurs heures ou si le destinataire ouvre l'e-mail six jours plus tard.

Le déroulé type d'une vente flash de 24 heures, tel que le documente ClickTimer et qu'on retrouve chez la plupart des outils :

1. Envoi du e-mail avec le minuteur evergreen de 24 h.
2. +12 heures : relance aux personnes qui n'ont pas cliqué, avec le même minuteur (les heures restantes se mettent à jour toutes seules, puisque le décompte vise une échéance réelle).
3. +22 heures : dernier appel.
4. +24 heures : l'image d'expiration prend le relais pour les retardataires.

Quelques repères de performance pour situer l'enjeu : selon le benchmark GetResponse repris par Tickvio, les e-mails de bienvenue affichent en moyenne un taux d'ouverture de 83,6 %, ce qui en fait le meilleur endroit pour un minuteur evergreen « 15 % valables 48 h ». Pour les paniers abandonnés avec Mailchimp connecté à Shopify ou WooCommerce, un minuteur « votre panier est réservé 24 h » donne une fenêtre visible à l'achat. 👉 [Configurer un minuteur evergreen avec la formule Power](https://sendtric.com/?via=794S6q)

## Ce que valent les alternatives (informations vérifiées, sans lien promotionnel)

Trois outils se partagent l'essentiel du marché aux côtés de Sendtric. Voici leurs conditions publiées, pour comparaison :

| Outil | Offre gratuite | Au-delà | Particularités |
| --- | --- | --- | --- |
| ClickTimer | 10 000 impressions/mois, sans filigrane | 0,23 € les 10 000 impressions, à l'usage, sans abonnement, crédits non expirants | Plus de 900 polices, réglages modifiables après l'envoi (appliqués instantanément aux e-mails déjà envoyés), impose le bloc Code |
| Tickvio | 20 000 vues/mois, sans carte bancaire | Formules payantes sur son site | Evergreen supporté ; première image du GIF rendue sous forme de texte d'échéance pour Outlook |
| MotionMail | Compte gratuit proposé | Version payante avec traduction dynamique | Référencé dans l'annuaire officiel d'intégrations de Mailchimp (fiche datée de février 2020) ; GIF temps réel à l'ouverture, 35+ langues, CDN mondial, suivi des vues |

Sur le coût réel, les modèles s'opposent. Sendtric facture un abonnement mensuel (facturé annuellement) ; ClickTimer facture à l'usage. Exemple chiffré avec les tarifs publiés : à 1 million de vues par mois, Sendtric Standard coûte 35 $, tandis que ClickTimer, au-delà de ses 10 000 impressions gratuites, reviendrait à environ 23 € (99 × 0,23 €). À 100 000 vues par mois, la formule Micro de Sendtric (8,25 $) reste compétitive face aux ~2 € d'usage chez ClickTimer, mais sans engagement de votre côté. Si votre volume est irrégulier et faible, les paliers gratuits de Tickvio (20 000 vues) ou ClickTimer (10 000 impressions sans filigrane) peuvent suffire.

## Les pièges à connaître avant d'envoyer

**Outlook pour ordinateur ne lit pas les GIF.** Il affiche la première image du GIF, figée. Tickvio contourne le problème en rendant cette première image sous forme de texte (« Se termine dimanche 23:59 »), pour que les utilisateurs d'Outlook reçoivent quand même l'information. Quelle que soit la solution retenue, envoyez-vous un test et vérifiez le rendu dans Outlook, Gmail, Apple Mail et sur mobile, en mode sombre compris.

**Oublier l'état expiré.** Décidez de ce que le minuteur affiche après zéro : une horloge à zéro ou une image « offre terminée ». Un lecteur tardif ne doit jamais tomber sur un compte à rebours cassé. ClickTimer permet même de modifier les réglages après l'envoi, les changements s'appliquant instantanément aux e-mails déjà partis.

**Une date fixe dans un flux permanent.** Si un minuteur vit dans un Customer Journey qui envoie en continu, une date fixe finira par expirer pour tout le monde. C'est précisément le cas d'usage des minuteurs evergreen.

**Enterrer le minuteur sous la ligne de flottaison.** Mailchimp le rappelle dans ses bonnes pratiques : placez le compte à rebours en haut de l'e-mail ou juste au-dessus du bouton d'action, avec des couleurs contrastées adaptées à votre marque. Associez-le à un texte d'urgence, dans l'objet autant que dans le corps : « Vite ! Plus que 2 heures pour profiter de -50 % ! » en objet, « Profitez de l'offre avant qu'il ne soit trop tard » en bouton. Et adaptez le fuseau horaire à celui du destinataire pour que « minuit » veuille dire la même chose pour tous.

**Mesurer avant de généraliser.** Mailchimp prend en charge les tests A/B : comparez une version avec minuteur et une sans, sur un échantillon suffisant par variante, avant de déployer le dispositif sur toute votre liste.

## Quel forfait Sendtric choisir, selon votre situation

- **Campagnes ponctuelles à date fixe, liste de moins de ~5 000 abonnés** : formule Free (0 $, 10 000 vues/mois). Vous ne payez rien tant que ce palier tient.
- **Campagnes régulières à date fixe, volume croissant** : Micro à 8,25 $/mois pour 150 000 vues, ou Standard à 35 $/mois pour 1 million.
- **Customer Journeys et automatisations avec échéance propre à chaque destinataire** : Power à 62,50 $/mois, la formule minimale pour les minuteurs à démarrage à l'envoi. C'est le seul cas où la montée en gamme est obligatoire.
- **Très gros volume ou déploiement avec accompagnement** : Enterprise, à partir de 185 $/mois, tarif détaillé sur devis.

Avant de payer, deux vérifications : le montant final facturé (les prix affichés sont mensuels avec facturation annuelle, en dollars) et votre volume d'ouvertures mensuel, pour ne pas payer un palier que la version gratuite couvrait déjà. 👉 [Commencer gratuitement avec Sendtric, 10 000 vues par mois sans carte bancaire](https://sendtric.com/?via=794S6q)
