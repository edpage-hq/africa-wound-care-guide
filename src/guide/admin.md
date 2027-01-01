<script setup>
import { withBase } from 'vitepress';
</script>

# Guide de l'administrateur

Les captures montrent des données fictives.

La console est réservée aux administrateurs d'un pays : chacun ne voit que le sien. La connexion
demande un second facteur (code reçu par e-mail, application d'authentification ou clé d'accès).
Toute lecture d'un contenu médical est journalisée.

Dans le menu, un nombre à côté de **Vérification**, **Comptes de proches**, **Alertes** et
**Litiges** indique ce qui attend une décision.

## Praticiens

- **Vérification** : ouvrez un dossier, contrôlez les pièces, confirmez le niveau, puis **Valider
  les pièces** ou **Refuser le dossier** avec un motif communiqué au candidat. Après le test,
  **Valider le praticien**.
- **Test d'admission** : publiez la banque de questions de chaque niveau (modèle CSV fourni) et
  ses ressources de formation. Répondez aux questions contestées depuis le dossier.
- **Praticiens** : cherchez un nom, ou filtrez par niveau et par situation. Le menu en bout de ligne
  permet de changer un niveau, suspendre, lever une suspension, résilier avec préavis, ou **effacer
  les téléphones** d'un praticien qui a perdu le sien. Le message indique combien de téléphones
  seront effacés ; aucun signifie qu'il n'en reste pas à joindre.

## Comptes de proches

Cette page liste les parents, tuteurs et personnes autorisées qui gèrent le compte d'un patient.
Filtrez par état ou par nom.

- **Accepter** ou **Refuser** : ouvrez d'abord les pièces. Une pièce d'identité ne prouve pas à elle
  seule le lien de parenté : vérifiez-le avant d'accepter. Le proche pourra demander des soins, payer
  et lire le dossier médical. En cas de refus, il lit votre motif et ses pièces sont supprimées.
- **Mettre fin** retire l'accès aussitôt, avec un motif. Si personne d'autre ne gère le compte et que
  le patient n'a pas de numéro à lui, plus personne ne peut l'ouvrir.
- **Devenu majeur** signale un enfant dont un parent gère encore le compte. Rien ne s'arrête seul.
- **Remettre au patient** lui donne son compte, même après la fin du lien. Vérifiez d'abord son
  identité, car le numéro saisi ouvrira le compte. Il reçoit un code par WhatsApp et vous le donne ;
  saisissez-le, puis **Remettre le compte**. Selon les réglages, ses proches gardent ou perdent leur
  accès.

Une personne autorisée par le patient n'attend pas votre accord : le code donné par le patient suffit.

## Séries de soins

Cette page montre les séries de pansements proposées par les praticiens et l'état de chaque séance.
**Arrêter et rembourser** met fin à la série et rembourse les séances qui n'ont pas eu lieu ;
**Rembourser la séance** n'en arrête qu'une. Les deux demandent un motif.

## Alertes et litiges

- **Alertes** : chaque ligne dit pourquoi elle est là : praticien qui n'a pas répondu, a refusé, a
  annulé ou a demandé trop de reports, nouvelle date refusée ou sans réponse. **Arrivée bloquée**
  signale trop de codes de présence faux, tant que le blocage dure. **Praticiens à examiner** liste
  ceux dont les absences atteignent le seuil réglé : après examen, choisissez **Marquer comme
  examiné** ; suspendez si besoin depuis **Praticiens**. **Payé, sans suite** signale un rendez-vous
  payé dont la date est passée sans arrivée enregistrée ni absence signalée : **Décider qui reçoit
  l'argent** rembourse le patient ou paie sa part au praticien. Filtrez par motif ou par praticien.
  Proposez un autre praticien, ou annulez et remboursez ; tranchez les reports restés sans réponse.
  Quand un praticien est suspendu ou s'en va, ses visites à venir apparaissent ici : confiez-les une
  par une à quelqu'un d'autre.
- **Litiges** : choisissez une ligne du tableau pour ouvrir sa fiche : présence enregistrée,
  messages envoyés aux deux parties, paiement, pénalité prévue par la grille, déclaration,
  réponse de l'autre partie et ordonnance jointe. Appliquez ensuite la pénalité, remboursez ou
  reportez. La décision demande un motif et ne se modifie plus. **Décidés** montre les litiges
  déjà tranchés.
- **Soin contesté** : le patient conteste un soin terminé, parfois déjà payé au praticien. La fiche
  indique la part du praticien et qui supporte un remboursement. **Annuler et rembourser** rend tout au
  patient ; **Le soin a eu lieu : clôturer** reconnaît le soin. Laissez au praticien le temps de
  répondre : un soin ne se conteste qu'une fois.

## Argent

- **Finances** : préparez les reversements, marquez-les comme versés, traitez les écarts avec
  l'agrégateur de paiement. **À récupérer auprès des praticiens** liste les soins remboursés après leur
  versement : la somme se déduit seule des prochains reversements. Si le praticien vous la rend
  directement, choisissez **Marquer comme rendu**.
- **Remboursements à envoyer**, dans **Finances** : voir [ci-dessous](#envoyer-un-remboursement).
- **Exports comptables** : téléchargez le journal d'écritures ou les transactions, ou créez un
  jeton d'accès en lecture. Le jeton n'est affiché qu'une fois.

<p>
  <img :src="withBase('/images/app/console-exports-fr.png')" alt="Exports comptables" width="640" />
</p>

### Envoyer un remboursement

Quand l'agrégateur de paiement ne rembourse pas lui-même, la plateforme calcule les sommes à rendre et
les liste dans **Finances**, sous **Remboursements à envoyer**. Le menu indique combien attendent.

1. Envoyez la somme affichée au numéro indiqué, sur le même réseau : c'est celui qui a payé, pas
   toujours celui du patient. La plateforme n'envoie pas l'argent à votre place.
2. Saisissez la **référence du transfert** donnée par l'opérateur.
3. Choisissez **Marquer comme envoyé**. Le patient voit alors son remboursement comme effectué, et les
   écritures comptables sont passées.

Ne marquez un remboursement qu'une fois l'argent parti : il ne se modifie plus ensuite. S'il attend
trop longtemps, il est signalé **En retard** et les administrateurs reçoivent une alerte ; le délai se
règle dans **Réglages**. Ces envois faits à la main ne sont pas comparés au relevé de l'agrégateur :
gardez la preuve de chaque transfert.

## Suivi

- **Notations** : les notes laissées par les patients et les praticiens.
- **Envois** : la livraison des messages par canal.
- **Journal d'accès** : qui a ouvert quel dossier, quand et depuis quel appareil, refus compris.
  Quand un proche agit pour un patient, c'est son nom qui est gardé. Filtrez par personne, élément,
  résultat ou dates. Le journal ne montre aucun contenu médical et
  ne se modifie pas. Une ligne dont les comptes sont inconnus ou supprimés est visible dans tous
  les pays.
- **Utilisateurs** : rechercher, suspendre et réactiver des comptes, ou envoyer un lien pour
  choisir un mot de passe. La console ne change ni l'adresse ni le mot de passe d'un compte.

## Textes et site

- **Textes juridiques** : publiez une version des conditions, de la convention ou de la politique
  de confidentialité. Une version publiée ne se modifie plus.
- **Contenus du site** : brouillon, relecture, puis mise en ligne. Un contenu médical attend la
  validation du comité médical.
- **Messages du site** : les messages du formulaire de contact.

<p>
  <img :src="withBase('/images/app/console-content-fr.png')" alt="Contenus du site" width="640" />
</p>

Voir aussi les [réglages](./settings).

<p>
  <img :src="withBase('/images/app/console-settings-fr.png')" alt="Réglages du pays" width="640" />
</p>
