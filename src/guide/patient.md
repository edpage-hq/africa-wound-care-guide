<script setup>
import { withBase } from 'vitepress';
</script>

# Guide du patient

Les captures montrent des données fictives.

L'application Patient sert à demander un soin, à le payer et à suivre son dossier. Les délais et
les montants sont fixés par pays : ceux qui s'appliquent à votre demande s'affichent dans
l'application.

## Créer un compte et se connecter

Vous pouvez vous inscrire avec votre numéro de téléphone, une adresse e-mail et un mot de passe,
Google ou Apple. Avec le numéro, un code à six chiffres arrive sur WhatsApp ; s'il ne peut pas y
arriver, il est envoyé par e-mail.

Dans votre profil :

- **Mes appareils** liste les téléphones connectés ; **Retirer** en déconnecte un.
- **Téléphone** : **Vérifier mon numéro** vous envoie un code sur WhatsApp.
- **Notifications** règle les messages que vous recevez.

## Choisir ses notifications

Dans votre profil, touchez **Notifications** :

- **Recevoir mes messages sur WhatsApp** donne votre accord, une fois votre numéro vérifié. Vous
  pouvez le retirer à tout moment.
- **Notifications du téléphone** indique si votre téléphone les autorise. Touchez la ligne pour le
  changer.
- **Email** sert quand un message n'a pas pu arriver autrement. Il ne peut pas être coupé.
- **Messages que vous pouvez couper** liste ceux que votre pays rend facultatifs, comme les
  **Rappels de rendez-vous**. Cette partie n'apparaît pas s'il n'y en a aucun.

Les codes, les demandes, les annulations, les changements de date, les litiges et les messages urgents
ne peuvent pas être coupés.

## Demander un soin

1. Touchez **Demander un soin**.
2. Répondez au questionnaire de **signes d'alerte**, lorsqu'il est affiché. En cas de signe grave,
   l'application vous oriente vers les urgences : suivez cette consigne.
3. Choisissez le **service** et le **lieu du soin** (à domicile ou au cabinet).
4. Indiquez votre position (**Utiliser ma position** ou **Chercher une adresse**) et, à domicile,
   un **repère** pour le praticien. Validez l'adresse au clavier et attendez **Position
   enregistrée** : une adresse modifiée ensuite doit être validée de nouveau.
5. Si vous avez une ordonnance, photographiez-la.
6. Choisissez un praticien et un créneau, dans la liste ou sur la carte lorsqu'elle est affichée. Le prix estimé comprend le déplacement.
7. Lisez et acceptez les conditions d'utilisation du service, puis **Envoyer la demande**.

La première consultation se fait en présentiel. Un pansement ou une autre prestation demande
d'avoir déjà consulté sur la plateforme.

<p class="shots">
  <img :src="withBase('/images/app/patient-request-fr.png')" alt="Choix du service et du lieu" width="240" />
  <img :src="withBase('/images/app/patient-practitioners-fr.png')" alt="Praticiens et créneaux proposés" width="240" />
  <img :src="withBase('/images/app/patient-appointment-fr.png')" alt="Détail d'un rendez-vous confirmé" width="240" />
</p>

## Payer

Le praticien doit d'abord accepter votre demande. Vous payez ensuite depuis le rendez-vous, avant la
date limite affichée ; sinon la demande est annulée. L'application propose les moyens de paiement
disponibles dans votre pays.

Par mobile money :

1. Touchez **Payer**, puis choisissez votre réseau, par exemple Flooz ou TMoney.
2. Vérifiez le numéro à débiter. Il peut être différent du vôtre, si un proche paie pour vous.
3. Touchez **Demander le paiement**.
4. Validez la demande reçue sur ce téléphone avec le code secret mobile money. L'application affiche
   le résultat dès que le paiement est confirmé.

Ne donnez jamais ce code : Africa Wound Care ne vous le demandera pas, ni dans l'application, ni par
message, ni par téléphone.

Si la demande est annulée ou expire, vous pouvez payer à nouveau. Si vous vous êtes trompé de numéro,
attendez qu'elle expire, puis recommencez.

**Mes paiements** donne le suivi et les reçus. Un solde dû se règle avant toute nouvelle demande.

### Être remboursé

Un remboursement peut être envoyé à la main par Africa Wound Care, sur le numéro qui a payé : il
n'est donc pas toujours immédiat. **Mes paiements** indique **Remboursement en cours**, puis
**Remboursé** une fois la somme envoyée.

## Le jour du soin

Ouvrez le rendez-vous et touchez **Code de présence** à l'arrivée du praticien. Montrez-lui le QR
qui s'affiche, ou donnez-lui les six chiffres placés dessous. Ne le faites qu'à ce moment-là. Le QR
et le code s'affichent aussi sans réseau, si vous avez ouvert l'application avec une connexion après
la confirmation du rendez-vous.

Si vous recevez un **message urgent** de votre praticien, ouvrez l'application aussitôt : la consigne à
suivre s'affiche sur l'accueil, puis en haut du rendez-vous.

## Confirmer le soin

Quand le praticien a terminé, le rendez-vous passe à l'état réalisé. Touchez **Confirmer le soin**
pour dire qu'il a bien eu lieu : le rendez-vous est clôturé. Sans réponse de votre part, il se
clôture seul à la date affichée. Si vous n'êtes pas d'accord, ne confirmez pas : contestez le soin.

## Contester un soin

Si le soin n'a pas eu lieu ou s'est mal passé, vous pouvez le contester, même une fois le rendez-vous
clôturé. La date limite est affichée dans le rendez-vous.

1. Ouvrez le rendez-vous et touchez **Contester le soin**.
2. Expliquez ce qui s'est passé, puis confirmez. Le praticien peut répondre une fois.
3. Africa Wound Care tranche : soit vous êtes remboursé, soit le soin est reconnu et le rendez-vous
   clôturé. Rien n'est remboursé avant cette décision, qui est définitive.

Selon votre pays, un soin que vous avez confirmé ne peut plus être contesté. Si le bouton ne
s'affiche pas, contactez le support.

## Suivre une série de pansements

Pendant ou après une visite, votre praticien peut vous proposer plusieurs pansements d'avance.
Retrouvez la proposition dans **Mes séries de soins**.

1. Lisez les dates, le prix par séance et le total de la série.
2. Acceptez les conditions si elles s'affichent, puis touchez **Approuver la série** avant la date
   limite. **Refuser la série** ne crée aucun rendez-vous.
3. Touchez **Payer la série** avant la date limite : la série se paie en une fois. Sans paiement à
   temps, elle est annulée en entier.

Chaque séance devient ensuite un rendez-vous ordinaire, avec son code de présence. La série indique
ce qui se passe si vous ne pouvez pas venir à une séance : selon votre pays, elle est reportée sans
remboursement, ou remboursée si vous l'annulez à temps. Pour arrêter toute la série, contactez le
support.

## Annuler ou reporter

Le rendez-vous indique jusqu'à quand l'annulation et le report sont sans frais. Passé ce délai,
une pénalité est retenue et le report n'est plus possible. Le nombre de reports est limité ;
l'application affiche ceux qui restent.

## Signaler un problème

Depuis le rendez-vous, vous pouvez signaler une absence, contester une pénalité ou un soin, puis
noter le praticien après le soin. **Contacter le support** ouvre WhatsApp : n'y transmettez aucune
information médicale.

## Mon dossier

**Mon dossier** réunit vos dossiers de plaie, rapports et ordonnances. Seuls vous et les praticiens
qui vous suivent y accèdent. Pour l'ouvrir à un nouveau praticien, touchez **Partager mon dossier
avec ce praticien** sur le rendez-vous ; **Retirer** met fin au partage.

## Gérer le compte d'un proche

Un parent, un tuteur ou une personne de confiance peut gérer le compte d'un patient depuis son propre
compte, si votre pays le permet.

### Ajouter un proche

Dans **Mes proches**, touchez **Ajouter un proche** et dites qui vous êtes :

- **Son père ou sa mère**, pour un enfant mineur, ou **Son tuteur**, pour un mineur ou une personne
  dépendante : donnez son nom, sa date de naissance et la photo des pièces demandées. Africa Wound
  Care vérifie en général la demande avant de vous donner accès ; vous êtes prévenu de la réponse.
- **Une personne de confiance** : saisissez le numéro du patient. Il reçoit un code et vous le donne
  s'il est d'accord.

Seul Africa Wound Care voit ces pièces.

### Agir pour lui

Touchez **Utiliser ce compte**. Son nom reste affiché en haut de l'écran : les demandes, les
paiements, les rendez-vous et le dossier sont alors les siens. **Mon compte** vous ramène au vôtre.
Son adresse, son numéro et son mot de passe ne vous sont pas ouverts. Le praticien voit qui gère le
compte.

Vos choix de notifications ne valent que pour vous : ils ne changent pas ce que reçoivent le patient
ou ses autres proches.

### Mettre fin à l'accès

- **Retirer**, à côté d'un compte que vous gérez, met fin à votre accès. Si personne d'autre ne peut
  ouvrir ce compte, il est supprimé : l'application vous prévient avant.
- Si un proche gère le vôtre, il apparaît sous **Qui gère mon compte**. **Retirer** lui enlève l'accès
  aussitôt, sans motif à donner.

### Remettre le compte à un enfant devenu majeur

À sa majorité, **Mes proches** vous invite à lui remettre son compte. Faites-le avec lui :

1. Touchez **Remettre le compte**. L'écran dit si vous garderez un accès ensuite.
2. Saisissez **son** numéro WhatsApp, pas le vôtre, puis **Envoyer le code au patient**.
3. Saisissez le code qu'il a reçu et touchez **Remettre le compte**.

Il se connecte désormais avec ce numéro et garde son dossier, ses rendez-vous et ses paiements. Vous
ne pouvez pas annuler cette remise.
