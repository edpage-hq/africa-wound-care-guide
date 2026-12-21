<script setup>
import { withBase } from 'vitepress';
</script>

# Administrator guide

Screenshots show made-up data.

The console is reserved to the administrators of a country: each sees only their own. Signing in
requires a second factor (a code by e-mail, an authenticator app or a passkey). Every read of
medical content is logged.

In the menu, a number next to the verification, alerts and disputes entries shows how many
await a decision.

Menu names below are given as the console shows them in English.

## Practitioners

- **Verification**: open a file, check the documents, confirm the level, then validate the
  documents or reject the file with a reason sent to the candidate. After the test, approve the
  practitioner.
- **Admission test**: publish the question bank of each level (CSV template provided) and its
  training resources. Answer disputed questions from the candidate's file.
- **Practitioners**: search by name, or filter by level and status. The menu at the end of a row
  lets you change a level, suspend, reinstate, terminate with notice, or erase the phones of a practitioner who lost theirs.

## Alerts and disputes

- **Alerts**: each row says why it is there: the practitioner did not answer, refused, cancelled or
  asked for too many changes, or the new date was refused or left without an answer. **Check-in
  locked** flags too many wrong presence codes, while the lock lasts. **Practitioners to examine**
  lists those whose absences reach the set threshold: once examined, choose **Mark as examined**;
  suspend them if needed from **Practitioners**. Filter by reason or practitioner. Offer another practitioner, or cancel and refund; settle reschedules
  left without an answer. When a practitioner is suspended or leaves, their visits to come are
  listed here: give them to someone else one by one.
- **Disputes**: pick a row of the table to open its details: recorded check-in, messages sent to
  both parties, payment, penalty set by the grid, statement, the other party's answer and the
  attached prescription. Then apply the penalty, refund or reschedule. The decision needs a
  reason and is final. The second tab lists the disputes already decided.

## Money

- **Finance**: prepare payouts, mark them as paid, handle differences with the payment
  aggregator.
- **Accounting exports**: download the journal or the transactions, or create a read token. The
  token is shown once.

<p>
  <img :src="withBase('/images/app/console-exports-en.png')" alt="Accounting exports" width="640" />
</p>

## Follow-up

- **Ratings**: what patients and practitioners left.
- **Deliveries**: message delivery per channel.
- **Access log**: who opened which record, when and from which device, refusals included. Filter by
  person, item, outcome or dates. The log shows no medical content and cannot be changed. A row
  whose accounts are unknown or deleted is visible in every country.
- **Users**: search, suspend and reactivate accounts, or send a link to choose a password. The
  console changes neither the address nor the password of an account.

## Texts and website

- **Legal texts**: publish a version of the terms, the agreement or the privacy policy. A
  published version no longer changes.
- **Website content**: draft, review, then publish. Medical content waits for the medical
  committee.
- **Website messages**: what the contact form received.

<p>
  <img :src="withBase('/images/app/console-content-en.png')" alt="Site content" width="640" />
</p>

See also the [settings](./settings).

<p>
  <img :src="withBase('/images/app/console-settings-en.png')" alt="Country settings" width="640" />
</p>
