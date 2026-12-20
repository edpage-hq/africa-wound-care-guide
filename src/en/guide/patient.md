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
- **Receive my messages on WhatsApp** gives or withdraws your consent.

## Request care

1. Tap **Request care**.
2. Answer the **warning signs** questions, when they are shown. On a serious sign, the app sends
   you to the emergency room: follow that instruction.
3. Choose the **service** and the **place of care** (at home or at the office).
4. Give your position (**Use my position** or **Search an address**) and, at home, a **landmark**
   for the practitioner.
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

The practitioner accepts your request first. You then pay from the appointment, by mobile money
or card, before the deadline shown; otherwise the request is cancelled. **My payments** shows
their state and the receipts. A balance due is paid before any new request.

## On the day

Open the appointment and give the **presence code** to the practitioner on arrival, and only
then.

If you get an **urgent message** from your practitioner, open the app at once: the instruction to
follow is shown on the home screen, then at the top of the appointment.

## Cancel or reschedule

The appointment shows until when cancelling and rescheduling are free. After that, a penalty is
kept and rescheduling is no longer possible. Reschedules are limited; the app shows how many
remain.

## Report a problem

From the appointment you can report an absence, dispute a penalty, and rate the practitioner
after the care. **Contact support** opens WhatsApp: send no medical information there.

## My records

**My records** holds your wound records, reports and prescriptions. Only you and the practitioners
who follow you can read it. To open it to a new practitioner, tap **Share my records with this
practitioner** on the appointment; **Stop sharing** ends it.
