<script setup>
import { withBase } from 'vitepress';
</script>

# Administrator guide

Screenshots show made-up data.

The console is reserved to the administrators of a country: each sees only their own. Signing in
requires a second factor (a code by e-mail, an authenticator app or a passkey). Every read of
medical content is logged.

In the menu, a number next to the verification, relatives' accounts, alerts and disputes entries
shows how many await a decision.

Menu names below are given as the console shows them in English.

## Practitioners

- **Verification**: open a file, check the documents, confirm the level, then validate the
  documents or reject the file with a reason sent to the candidate. After the test, approve the
  practitioner.
- **Admission test**: publish the question bank of each level (CSV template provided) and its
  training resources. Answer disputed questions from the candidate's file.
- **Practitioners**: search by name, or filter by level and status. The menu at the end of a row
  lets you change a level, suspend, reinstate, terminate with notice, or erase the phones of a
  practitioner who lost theirs.

## Relatives' accounts

This page lists the parents, guardians and authorised people who manage a patient's account. Filter
by status or name.

- **Accept** or **Refuse**: open the documents first. An identity document alone does not prove the
  family link: check it before you accept. The relative will be able to request care, pay and read
  the medical record. If you refuse, they read your reason and their documents are deleted.
- **End** takes the access away at once, with a reason. If nobody else manages the account and the
  patient has no number of their own, nobody can open it any more.
- **Now an adult** flags a child whose account a parent still manages. Nothing stops by itself.
- **Hand over to the patient** gives them their account, even after the link has ended. Check who
  they are first, since the number you enter will open the account. They receive a code by WhatsApp
  and give it to you; enter it, then **Hand the account over**. Depending on the settings, their
  relatives keep or lose their access.

A person authorised by the patient does not wait for you: the code the patient gives is enough.

## Care series

This page shows the series of dressings proposed by practitioners and the state of each session.
**Stop and refund** ends the series and refunds the sessions that did not take place; **Refund the
session** stops only one. Both ask for a reason.

## Alerts and disputes

- **Alerts**: each row says why it is there: the practitioner did not answer, refused, cancelled or
  asked for too many changes, or the new date was refused or left without an answer. **Check-in
  locked** flags too many wrong presence codes, while the lock lasts. **Practitioners to examine**
  lists those whose absences reach the set threshold: once examined, choose **Mark as examined**;
  suspend them if needed from **Practitioners**. **Paid, no follow-up** flags a paid appointment
  whose date has passed with no arrival nor absence recorded: **Decide who gets the money** refunds
  the patient or pays the practitioner their share. Filter by reason or practitioner. Offer another
  practitioner, or cancel and refund; settle reschedules left without an answer. When a practitioner
  is suspended or leaves, their visits to come are listed here: give them to someone else one by
  one.
- **Disputes**: pick a row of the table to open its details: recorded check-in, messages sent to
  both parties, payment, penalty set by the grid, statement, the other party's answer and the
  attached prescription. Then apply the penalty, refund or reschedule. The decision needs a
  reason and is final. The second tab lists the disputes already decided.
- **Contested care**: the patient contests a finished care, sometimes already paid to the practitioner.
  The details show the practitioner's share and who bears a refund. **Cancel and refund** gives
  everything back to the patient; **The care took place: close** upholds the care. Give the
  practitioner time to answer: a care can be contested only once.

## Money

- **Finance**: prepare payouts, mark them as paid, handle differences with the payment
  aggregator. **To recover from practitioners** lists care refunded after it was paid out: the amount is
  deducted from the next payouts by itself. If the practitioner gives it back directly, choose **Mark as
  given back**.
- **Refunds to send**, in **Finance**: see [below](#send-a-refund).
- **Accounting exports**: download the journal or the transactions, or create a read token. The
  token is shown once.

<p>
  <img :src="withBase('/images/app/console-exports-en.png')" alt="Accounting exports" width="640" />
</p>

### Send a refund

When the payment aggregator does not refund by itself, the platform works out the amounts to give back
and lists them in **Finance**, under **Refunds to send**. The menu shows how many are waiting.

1. Send the amount shown to the number given, on the same network: it is the one that paid, not always
   the patient's. The platform does not send the money for you.
2. Enter the **transfer reference** given by the operator.
3. Choose **Mark as sent**. The patient then sees the refund as done, and the accounting entries are
   recorded.

Mark a refund only once the money is gone: it can no longer be changed afterwards. If it waits too
long, it is flagged **Late** and the administrators get an alert; the delay is set in **Settings**.
These transfers made by hand are not compared with the aggregator's statement: keep the proof of each
one.

## Follow-up

- **Ratings**: what patients and practitioners left.
- **Deliveries**: message delivery per channel.
- **Access log**: who opened which record, when and from which device, refusals included. When a
  relative acts for a patient, the relative's name is kept. Filter by person, item, outcome or
  dates. The log shows no medical content and cannot be changed. A row whose accounts are unknown or
  deleted is visible in every country.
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
