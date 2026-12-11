---
title: Awor privacy policy
permalink: /privacy
---

# Awor privacy policy

*Last updated: 11 December 2026*

Awor shows you, live, how long you've been inside the apps you choose. The apps you pick and your daily totals stay on your phone. One small thing does leave it: the signal that keeps your clock moving while Awor is closed. This page says exactly what that is.

## The short version

- **The apps you pick and your daily totals stay on your phone.** So do your visits, receipts, goal and settings.
- **We don't collect your name, email or contact details.** This version of Awor has no sign-in.
- **To move the clock while Awor is closed, your phone sends small timing signals through our server to Apple.** They carry no app names and no totals. Our server keeps none of them.
- **Our server's host keeps a short request log**, which includes your IP address. We use it only to find faults.
- **We don't sell or share your data** with advertisers, data brokers or analytics companies, and we don't track you across other companies' apps or websites.

## Who we are

Awor is made by Michael Kassim, in the United Kingdom. Contact: [awor6580@gmail.com](mailto:awor6580@gmail.com).

## What stays on your phone

All of this is kept only on your iPhone, inside Awor and the parts of Awor that iOS runs in the background:

- **Which apps you track.** You pick them in Apple's own app list. Apple gives Awor a sealed reference for each choice, not a list of your apps.
- **The app names Awor shows you.**
- **Your visits:** when each started and ended, how long it lasted, and its receipt.
- **Your day totals, your limit and your settings** (Stopwatch or Timer).
- **The daily screen time you type in** when you first set Awor up, if you do.
- **Your year's figures**, worked out on the phone from the Screen Time data available to Awor.
- **A technical record** of the signals Awor uses to tell when you've left an app. It has a size limit and stays on the phone.

We can't see any of it. If you delete Awor, it goes with the app.

## What leaves your phone, and why

### The island signal (our server)

When you open an app you track, Awor is usually asleep. To put the clock in your Dynamic Island, keep it moving and stop it, your phone sends a small message to our server. The server passes it to Apple, and Apple delivers it to your island.

**Each message carries at most these things, and nothing else:**

| Item | What it is |
|---|---|
| Kind | start, update, goal point, end, or tidy-up |
| An address for your island | either the push address Apple gives Awor for opening an island, or the name of the private channel our server made for this visit |
| One time | when the clock should hold still, or when the Lock Screen card should go |
| A goal-point number | 0 to 99. On Stopwatch, how many half hours this visit has passed. On Timer, which of your goal points you've passed today. |
| A retry flag | yes or no: a repeat of a close that failed |

Our server refuses any message with anything else in it.

**Never sent:** which app you're in, your totals, your goal, any words from the screen, your name, your email, or any device ID other than Apple's push address.

**How often:** one message when a visit starts, then about one every one to two minutes while you stay, then one at the end.

**What our server keeps:** for each visit it opens a private channel with Apple and keeps that channel's name (a random string Apple makes), the hour to delete it by, and the latest hour it may be kept to. Nothing else goes with it: no push address, no app, no person, and no time finer than the hour. The name is deleted within about two hours of the visit ending, or about six to seven hours after the last message if the visit's close never arrived.

For up to an hour, it also keeps a scrambled count of how many times a phone has opened an island, so one phone can't block everyone else's. The scramble changes every hour and the count is deleted. Our server writes nothing you send into its logs.

**What our host keeps.** Our server runs on Supabase. Supabase keeps a request log that records, for each message, the time, your IP address, a rough location worked out from it (city, region and time zone), and the label iOS adds to web requests, which names the app and system version. It doesn't record the message itself. Supabase keeps this log for up to 7 days. We read it only to find faults, never to learn about you.

**What someone running the server could work out.** Messages arrive while you're in a tracked app. So whoever runs the server could tell *when* someone was in one of their tracked apps, roughly for how long, and when a goal point was reached. They couldn't tell which app. With the IP address in the host's log, they could group messages that come from the same network. We tell you this because it's true, not because we do it.

**Where it runs.** Awor's Supabase project, with everything our server keeps, is in the EU (Ireland).

### Apple

Awor is built on Apple's own tools, and Apple handles some data under [Apple's privacy policy](https://www.apple.com/legal/privacy/):

- **Screen Time.** Awor uses Apple's Screen Time framework, with your permission, given with Face ID. Apple decides what Awor can see: sealed references to what you picked, and signals that you're still using it. You can switch this off in iOS Settings at any time.
- **Push notifications.** Apple delivers every island message. Apple sees what our server sends it: your island's address or channel, the times, the goal-point number, and fixed words such as "Clock started" and "Time check".
- **The App Store and your subscription.** Apple handles downloads, the subscription and every payment. Awor asks Apple, on your phone, whether your subscription is active; that answer stays on your phone. We never see your card or your Apple Account, and we don't receive your purchase history. Manage or cancel your subscription in your Apple Account settings.
- **Analytics you choose to share.** If you turn on sharing with app developers in iOS Settings, Apple gives us crash reports and app statistics. Apple decides what these contain.
- **TestFlight.** If you test Awor through TestFlight, Apple shares with us your name and email (as we invited you), your device model and iOS version, your installation date, how many times you used the beta, and crash reports. If you send feedback through TestFlight, we also get your screenshot and comments, with device details such as battery level, carrier, time zone, connection type and free disk space.

### What you choose to send

- **Emails** you send to [awor6580@gmail.com](mailto:awor6580@gmail.com).
- **Your year's card.** Share sends a picture of your figures, and only when you tap Share. You choose who gets it through the iOS share sheet. Awor sends nothing itself. Saving it to Photos only adds the picture; Awor can't see your photos.

We keep emails only as long as we need them to answer you, and delete them when you ask.

## What we never do

- Sell your data, or share it with advertisers, data brokers or analytics companies.
- Track you across other companies' apps or websites.
- Read your messages, your browsing, or anything inside the apps you track.

## How long things are kept

| What | Where | How long |
|---|---|---|
| Your apps, visits, totals, settings, technical record | Your iPhone | Until you delete them or Awor |
| A visit's channel name and its delete-by hours | Our server | About two hours after the visit ends; about six to seven hours after the last message if the close never arrived |
| A scrambled count of the islands a phone has opened | Our server | Up to an hour |
| Request log (time, IP address, rough location, app and iOS label) | Supabase | Up to 7 days |
| Emails you send us | Our email | Until answered, or until you ask us to delete them |
| TestFlight and App Store data | Apple, shown to us in App Store Connect | Apple's terms |

## Your choices

- **Stop the signal:** stop tracking your apps (Settings, then Apps), or let your plan end. With no visit on the clock, nothing is sent.
- **Stop Screen Time access:** in iOS Settings, under Screen Time.
- **Delete everything on your phone:** delete Awor.
- **Anything you've sent us:** email [awor6580@gmail.com](mailto:awor6580@gmail.com) to see, correct or delete it. We'll answer within 30 days.

## Your rights

UK data protection law gives you the right to ask for a copy of what we hold about you, to have it corrected or deleted, and to object to how we use it. We hold very little: only emails you send us, and for up to 7 days the host's request log. To use these rights, email [awor6580@gmail.com](mailto:awor6580@gmail.com). If you're unhappy with our answer, you can complain to the Information Commissioner's Office (ico.org.uk).

Why we use what we use: the island signal and its request log exist to run the clock you asked for and to keep it working. Apple and Supabase handle this data for us; some of it may be processed outside the UK, under their own safeguards.

## Children

Awor is for people managing their own phone. It isn't a parental-control app, and it isn't meant for children under 13.

## Changes

If this policy changes, we'll update the date at the top and say what changed in the next Awor update's notes.

## Contact

Michael Kassim, United Kingdom. [awor6580@gmail.com](mailto:awor6580@gmail.com).

