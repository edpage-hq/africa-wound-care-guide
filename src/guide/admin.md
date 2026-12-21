<script setup>
import { withBase } from 'vitepress';
</script>

# Guide de l'administrateur

Les captures montrent des données fictives.

La console est réservée aux administrateurs d'un pays : chacun ne voit que le sien. La connexion
demande un second facteur (code reçu par e-mail, application d'authentification ou clé d'accès).
Toute lecture d'un contenu médical est journalisée.

Dans le menu, un nombre à côté de **Vérification**, **Alertes** et **Litiges** indique
ce qui attend une décision.

## Praticiens

- **Vérification** : ouvrez un dossier, contrôlez les pièces, confirmez le niveau, puis **Valider
  les pièces** ou **Refuser le dossier** avec un motif communiqué au candidat. Après le test,
  **Valider le praticien**.
- **Test d'admission** : publiez la banque de questions de chaque niveau (modèle CSV fourni) et
  ses ressources de formation. Répondez aux questions contestées depuis le dossier.
- **Praticiens** : cherchez un nom, ou filtrez par niveau et par situation. Le menu en bout de
  ligne permet de changer un niveau, suspendre, lever une suspension, résilier avec
  préavis, ou **effacer les téléphones** d'un praticien qui a perdu le sien. Le message indique combien de
  téléphones seront effacés ; aucun signifie qu'il n'en reste pas à joindre.

## Alertes et litiges

- **Alertes** : chaque ligne dit pourquoi elle est là : praticien qui n'a pas répondu, a refusé,
  a annulé ou a demandé trop de reports, nouvelle date refusée ou sans réponse. **Arrivée bloquée**
  signale trop de codes de présence faux, tant que le blocage dure. **Praticiens à examiner** liste
  ceux dont les absences atteignent le seuil réglé : après examen, choisissez **Marquer comme
  examiné** ; suspendez si besoin depuis **Praticiens**. Filtrez par motif ou par praticien. Proposez un autre praticien, ou annulez et remboursez ; tranchez les
  reports restés sans réponse. Quand un praticien est suspendu ou s'en va, ses visites à venir
  apparaissent ici : confiez-les une par une à quelqu'un d'autre.
- **Litiges** : choisissez une ligne du tableau pour ouvrir sa fiche : présence enregistrée,
  messages envoyés aux deux parties, paiement, pénalité prévue par la grille, déclaration,
  réponse de l'autre partie et ordonnance jointe. Appliquez ensuite la pénalité, remboursez ou
  reportez. La décision demande un motif et ne se modifie plus. **Décidés** montre les litiges
  déjà tranchés.

## Argent

- **Finances** : préparez les reversements, marquez-les comme versés, traitez les écarts avec
  l'agrégateur de paiement.
- **Exports comptables** : téléchargez le journal d'écritures ou les transactions, ou créez un
  jeton d'accès en lecture. Le jeton n'est affiché qu'une fois.

<p>
  <img :src="withBase('/images/app/console-exports-fr.png')" alt="Exports comptables" width="640" />
</p>

## Suivi

- **Notations** : les notes laissées par les patients et les praticiens.
- **Envois** : la livraison des messages par canal.
- **Journal d'accès** : qui a ouvert quel dossier, quand et depuis quel appareil, refus compris.
  Filtrez par personne, élément, résultat ou dates. Le journal ne montre aucun contenu médical et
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
