<script setup>
import { withBase } from 'vitepress';
</script>

# Guide du praticien

Les captures montrent des données fictives.

## S'inscrire et être activé

L'inscription se fait sur le site, dans l'**espace candidat** :

1. Renseignez votre profil : pays d'exercice, qualité, numéro d'inscription à l'ordre et, s'il est
   demandé, niveau déclaré.
2. Déposez les pièces demandées (diplôme, assurance de responsabilité civile…), puis **Envoyer mon
   dossier**.
3. Après vérification des pièces, passez le **test d'admission**. Il est chronométré. En cas
   d'échec, des ressources ciblent les domaines manqués et vous pouvez le repasser après un délai.
4. Après validation, **signez la convention** : votre compte praticien devient actif.

Un dossier refusé porte un motif : corrigez-le et renvoyez-le.

## L'application Praticien

Elle n'est utilisable qu'avec un compte activé. Elle exige que le téléphone soit protégé par un
code, et se verrouille d'elle-même. Si vous perdez le téléphone, prévenez l'administrateur : ses
données sont effacées à son prochain contact avec le réseau, même si vous avez déjà changé votre mot
de passe.

**Prise en main**, sur l'accueil, rappelle comment utiliser l'agenda, les rendez-vous, la présence, le
dossier de soins et le mode hors ligne.

## Recevoir ses alertes sur WhatsApp

Les demandes ont une limite de réponse : faites ce réglage dès votre première connexion.

1. Dans votre profil, touchez **Vérifier mon numéro**. Saisissez votre numéro WhatsApp, puis
   **Recevoir le code**.
2. Saisissez le code reçu et touchez **Vérifier**.
3. Revenez au profil, ouvrez **Notifications** et activez **Recevoir mes messages sur WhatsApp**.

Sans ces étapes, vous n'êtes prévenu que par les notifications du téléphone ou par e-mail. L'écran
**Notifications** indique aussi si votre téléphone les autorise, et permet de couper les messages
facultatifs, comme les **Rappels de rendez-vous**. Les demandes, les annulations, les changements de
date, les litiges et les codes ne peuvent pas être coupés.

## Proposer ses disponibilités

Dans **Mon agenda et ma zone** :

- choisissez **À domicile**, **À mon cabinet** ou les deux ;
- indiquez votre position, puis la distance que vous parcourez (domicile) ou l'adresse du cabinet,
  et **Enregistrer** ;
- ajoutez vos créneaux. Chaque créneau reçoit un seul rendez-vous ; un créneau réservé ne se
  retire pas.

Sans créneau, aucun patient ne peut vous réserver.

<p class="shots">
  <img :src="withBase('/images/app/practitioner-getting-started-fr.png')" alt="Prise en main" width="240" />
  <img :src="withBase('/images/app/practitioner-schedule-fr.png')" alt="Mon agenda et ma zone" width="240" />
</p>

## Répondre aux demandes

**Mes rendez-vous** liste les demandes. **Accepter** ou **Refuser** avant la limite affichée ;
sans réponse, la demande est confiée à un autre praticien. L'adresse du patient n'apparaît
qu'après votre acceptation. Avant le soin, consultez l'ordonnance jointe et les réponses aux
signes d'alerte.

Vous pouvez proposer une nouvelle date ou annuler, avec un motif.

**Compte géré par** indique qu'un parent, un tuteur ou une personne de confiance agit pour le patient
dans l'application.

<p class="shots">
  <img :src="withBase('/images/app/practitioner-appointment-fr.png')" alt="Une demande à accepter ou refuser" width="240" />
</p>

## Sur place

1. **Enregistrer la présence** : visez le QR affiché sur le téléphone du patient, ou touchez
   **Saisir le code à six chiffres**. Après plusieurs codes erronés, la saisie est bloquée un
   moment ; le QR reste accepté. La localisation du téléphone doit être activée.
2. Remplissez le **Dossier de soins** : nouvelle plaie ou observation, photos (avec le
   consentement du patient), rapport et ordonnances.
3. **Signer** un document le fige : seule une nouvelle version le corrige.
4. **Terminer le soin**. Le patient confirme ensuite que le soin a eu lieu ; sans réponse, le
   rendez-vous se clôture seul à la date affichée.

En cas de signe grave, **Signaler un cas urgent** envoie au patient un message urgent ;
la consigne de se rendre aux urgences s'affiche dans son application. Dites-la-lui aussi de vive
voix. Un retard ou une absence se signale depuis le rendez-vous.

## Répondre à un soin contesté

Un patient peut contester un soin terminé, même après votre reversement. Le rendez-vous passe alors en
litige :

1. Ouvrez-le, touchez **Répondre à la contestation** et donnez votre version. Vous ne pouvez répondre
   qu'une fois.
2. Le dossier de soins reste ouvert : complétez-le si besoin.
3. Africa Wound Care tranche. Si le soin est reconnu, votre part vous revient. Si le patient est
   remboursé, elle est reprise, sauf si votre pays a choisi de vous la laisser.

## Proposer une série de pansements

Depuis une visite en cours ou terminée, touchez **Proposer une série** :

1. Choisissez la date de la première séance, les jours entre deux séances et leur nombre. Vous devez
   être libre à chaque date.
2. **Envoyer au patient**. Il voit les dates et le prix total, puis approuve et paie la série en une
   fois.

**Mes séries de soins** montre où en est chaque proposition. Tant que le patient n'a pas répondu,
**Retirer la proposition** l'annule ; il faut le faire avant d'en proposer une autre depuis la même
visite. Une fois la série approuvée, chaque séance est un rendez-vous déjà accepté : enregistrez la
présence et remplissez le dossier à chacune. Votre part est comptée séance par séance.

## Sans réseau

La présence, les plaies, les photos, les rapports et les ordonnances se saisissent hors ligne :
ils sont chiffrés sur le téléphone et envoyés au retour du réseau. Le nombre de saisies en attente
reste affiché. Accepter une demande ou consulter vos paiements exige une connexion.

- Ouvrez vos rendez-vous avant de partir : l'application garde alors ce qu'il faut pour la visite.
- L'envoi se fait application ouverte.
- Une ordonnance écrite hors ligne n'est vérifiable qu'après son envoi.
- Une saisie refusée est signalée dans **Saisies à vérifier**, avec la raison. Vous pouvez la relire,
  la **Corriger**, la **Renvoyer** ou la **Supprimer**. Après un mauvais code de présence, corrigez le
  code : l'heure d'arrivée est gardée, et les documents de la visite partent ensuite.
- Si rien ne part, le bandeau dit pourquoi : réseau, erreur du serveur ou accès suspendu. Vos saisies
  restent sur le téléphone.

## Reversements

**Mes reversements** affiche le montant à reverser, les versements et le détail de chaque part,
commission déduite.

- **Soins contestés, en attente de décision** : votre part sur ces soins, bloquée jusqu'à la décision.
- **À déduire de vos prochains reversements** : la part d'un soin remboursé au patient alors qu'elle
  vous était déjà versée. Tant qu'il reste une somme à rendre, vous ne pouvez pas supprimer votre
  compte.
