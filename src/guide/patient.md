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
- **Recevoir mes messages sur WhatsApp** donne ou retire votre accord.

## Demander un soin

1. Touchez **Demander un soin**.
2. Répondez au questionnaire de **signes d'alerte**, lorsqu'il est affiché. En cas de signe grave,
   l'application vous oriente vers les urgences : suivez cette consigne.
3. Choisissez le **service** et le **lieu du soin** (à domicile ou au cabinet).
4. Indiquez votre position (**Utiliser ma position** ou **Chercher une adresse**) et, à domicile,
   un **repère** pour le praticien.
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

Le praticien doit d'abord accepter votre demande. Vous payez ensuite depuis le rendez-vous, par
mobile money ou carte, avant la date limite affichée ; sinon la demande est annulée. **Mes
paiements** donne le suivi et les reçus. Un solde dû se règle avant toute nouvelle demande.

## Le jour du soin

Ouvrez le rendez-vous et touchez **Code de présence** à l'arrivée du praticien. Montrez-lui le QR
qui s'affiche, ou donnez-lui les six chiffres placés dessous. Ne le faites qu'à ce moment-là. Le QR
et le code s'affichent aussi sans réseau, si vous avez ouvert l'application avec une connexion après
la confirmation du rendez-vous.

Si vous recevez un **message urgent** de votre praticien, ouvrez l'application aussitôt : la consigne à
suivre s'affiche sur l'accueil, puis en haut du rendez-vous.

## Annuler ou reporter

Le rendez-vous indique jusqu'à quand l'annulation et le report sont sans frais. Passé ce délai,
une pénalité est retenue et le report n'est plus possible. Le nombre de reports est limité ;
l'application affiche ceux qui restent.

## Signaler un problème

Depuis le rendez-vous, vous pouvez signaler une absence, contester une pénalité, puis noter le
praticien après le soin. **Contacter le support** ouvre WhatsApp : n'y transmettez aucune
information médicale.

## Mon dossier

**Mon dossier** réunit vos dossiers de plaie, rapports et ordonnances. Seuls vous et les praticiens
qui vous suivent y accèdent. Pour l'ouvrir à un nouveau praticien, touchez **Partager mon dossier
avec ce praticien** sur le rendez-vous ; **Retirer** met fin au partage.
