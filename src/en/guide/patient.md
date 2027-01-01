<script setup>
import { withBase } from 'vitepress';
</script>

# Patient guide

Screenshots show made-up data.

The Patient app is used to ask for care, pay for it and follow your record. Delays and amounts
are set for each country: those that apply to your request are shown in the app.

## Create an account and sign in

You can register with your phone number, an e-mail address and a password, Google or Apple. With
the number, a six-digit code arrives on WhatsApp; if it cannot get there, it is sent by e-mail.

In your profile:

- **My devices** lists the signed-in phones; **Remove** signs one out.
- **Phone**: **Verify my number** sends you a code on WhatsApp.
- **Notifications** sets the messages you receive.

## Choose your notifications

In your profile, tap **Notifications**:

- **Receive my messages on WhatsApp** gives your consent, once your number is verified. You can
  withdraw it at any time.
- **Phone notifications** says whether your phone allows them. Tap the line to change it.
- **Email** is used when a message could not reach you another way. It cannot be turned off.
- **Messages you can turn off** lists those your country makes optional, such as **Appointment
  reminders**. This part is not shown when there is none.

Codes, requests, cancellations, changes of date, disputes and urgent messages cannot be turned off.

## Request care

1. Tap **Request care**.
2. Answer the **warning signs** questions, when they are shown. On a serious sign, the app sends
   you to the emergency room: follow that instruction.
3. Choose the **service** and the **place of care** (at home or at the office).
4. Give your position (**Use my position** or **Search an address**) and, at home, a **landmark**
   for the practitioner. Submit the address from the keyboard and wait for **Position saved**: an
   address changed afterwards must be submitted again.
5. If you have a prescription, photograph it.
6. Choose a practitioner and a time slot, from the list or on the map when it is shown. The estimated price includes travel.
7. Read and accept the terms of the service, then **Send the request**.

The first consultation is in person. A dressing or another service requires a previous
consultation on the platform.

<p class="shots">
  <img :src="withBase('/images/app/patient-request-en.png')" alt="Choosing the service and place" width="240" />
  <img :src="withBase('/images/app/patient-practitioners-en.png')" alt="Practitioners and time slots" width="240" />
  <img :src="withBase('/images/app/patient-appointment-en.png')" alt="A confirmed appointment" width="240" />
</p>

## Pay

The practitioner accepts your request first. You then pay from the appointment, before the deadline
shown; otherwise the request is cancelled. The app offers the payment methods available in your
country.

By mobile money:

1. Tap **Pay**, then choose your network, for example Flooz or TMoney.
2. Check the number to debit. It may differ from yours, if a relative pays for you.
3. Tap **Request the payment**.
4. Approve the request received on that phone with the mobile money secret code. The app shows the
   result as soon as the payment is confirmed.

Never give this code: Africa Wound Care will not ask you for it, in the app, by message or by phone.

If the request is cancelled or expires, you can pay again. If the number was wrong, wait for the
request to expire, then start again.

**My payments** shows the state of each payment and the receipts. A balance due is paid before any new
request.

### Getting a refund

Africa Wound Care may send a refund by hand, to the number that paid, so it is not always immediate.
**My payments** shows **Refund under way**, then **Refunded** once the money is sent.

## On the day

Open the appointment and give the **presence code** to the practitioner on arrival, and only
then.

If you get an **urgent message** from your practitioner, open the app at once: the instruction to
follow is shown on the home screen, then at the top of the appointment.

## Confirm the care

Once the practitioner has finished, the appointment is marked as done. Tap **Confirm the care** to say
that it took place: the appointment is closed. Without an answer from you, it closes by itself on
the date shown. If you disagree, do not confirm: contest the care.

## Contest a care

If the care did not take place or went wrong, you can contest it, even once the appointment is closed.
The deadline is shown on the appointment.

1. Open the appointment and tap **Contest the care**.
2. Explain what happened, then confirm. The practitioner can answer once.
3. Africa Wound Care decides: either you are refunded, or the care stands and the appointment is
   closed. Nothing is refunded before this decision, which is final.

Depending on your country, a care you have confirmed can no longer be contested. If the button is not
shown, contact the support.

## Follow a series of dressings

During or after a visit, your practitioner can propose several dressings in advance. Find the
proposal in **My care series**.

1. Read the dates, the price per session and the total for the series.
2. Accept the terms if they are shown, then tap **Approve the series** before the deadline.
   **Decline the series** creates no appointment.
3. Tap **Pay the series** before the deadline: the whole series is paid in a single payment.
   Without payment in time, all of it is cancelled.

Each session then becomes an ordinary appointment, with its presence code. The series says what
happens if you cannot attend a session: depending on your country, it is moved to another date
without a refund, or refunded if you cancel in time. To stop the whole series, contact the support.

## Cancel or reschedule

The appointment shows until when cancelling and rescheduling are free. After that, a penalty is
kept and rescheduling is no longer possible. Reschedules are limited; the app shows how many
remain.

## Report a problem

From the appointment you can report an absence, dispute a penalty, contest a care, and rate
the practitioner after the care. **Contact support** opens WhatsApp: send no medical information there.

## My records

**My records** holds your wound records, reports and prescriptions. Only you and the practitioners
who follow you can read it. To open it to a new practitioner, tap **Share my records with this
practitioner** on the appointment; **Stop sharing** ends it.

## Manage a relative's account

A parent, a guardian or a trusted person can manage a patient's account from their own account, if
your country allows it.

### Add a relative

In **My relatives**, tap **Add a relative** and say who you are:

- **Their father or mother**, for a child under age, or **Their guardian**, for a minor or a
  dependent person: give their name, their date of birth and a photo of the documents asked for.
  Africa Wound Care usually checks the request before giving you access; you are told the answer.
- **Someone they trust**: enter the patient's number. They receive a code and give it to you if they
  agree.

Only Africa Wound Care sees these documents.

### Act for them

Tap **Use this account**. Their name stays at the top of the screen: requests, payments,
appointments and records are then theirs. **My account** takes you back to yours. Their address,
number and password are not open to you. The practitioner sees who manages the account.

Your notification choices apply to you only: they do not change what the patient or their other
relatives receive.

### End the access

- **Remove**, next to an account you manage, ends your access. If nobody else can open that account,
  it is deleted: the app warns you first.
- If a relative manages yours, they are listed under **Who manages my account**. **Remove** takes
  their access away at once, with no reason to give.

### Hand the account over to a child who came of age

When they come of age, **My relatives** invites you to hand their account over. Do it with them:

1. Tap **Hand the account over**. The screen says whether you keep an access afterwards.
2. Enter **their** WhatsApp number, not yours, then **Send the code to the patient**.
3. Enter the code they received and tap **Hand the account over**.

They now sign in with that number and keep their record, appointments and payments. You cannot undo
this.
