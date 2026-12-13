---
layout: post
date: 2026-12-13 15:43:10 +0800
title: My own FuelWatch WA app in 1 hour
categories:
- diary
image: assets/img/posts/2026-12-13-my-own-fuelwatch-wa-app-in-1-hour.png
---
Yesterday was a very interesting, to me, tipping point in AI development.

For a couple of reasons:

- In WA, making a FuelWatch app is a bit a meme. FuelWatch is the government open data service that broadcasts petrol (gasoline) prices daily.
- Software development while travelling has always been “my thing”.

Consider this an exemplar for my goal for the year which was to learn new things and expose them to others, which hard-pivoted into AI-assisted coding.

Here’s the real proof point of the pivot - at the start of the year I backed and purchased the Clicks Power Keyboard for my phone l, expecting I’d need the screen space and access to quirky symbols for coding. Now I’m just using autocomplete and plain English.

Consider this also an announcement of MyPyStub’s claim in this space. It’s now AI-forward, hosting its own shareable skills and owing to not being in the App Store, isn’t locked down yet and allows web and Toga-based mini-apps to be developed with version control.

The other excellent thing from my perspective is that this can be done for free. This sample was done with a free Gemini account only and directly from my phone with the TestFlight app version of MyPyStub.

The app idea is straightforward - download a data source and tailor it to my needs, which was don’t just show me the retail price, but the price after any discounts I personally can use and across multiple similar fuel types.

MyPyStub’s New button now has an option for From AI. In that you can either create a prompt and embed the skill or you can transfer the skill as a document then write the prompt yourself. (The skills can also be found on GitHub without the app when not coding on the device.) I’m trying to cater to AI apps with differing levels of support for attaching documents or reading the web.

Gemini supports everything so I chose the share the skill option. Most chatbots need to be instructed to share the whole script every time, which gets progressively slower naturally. Always wait until the end before pressing Copy! But once you do it’s just a matter of sharing/pasting into MyPyStub and trying to run the script. Bingo, instant app development.

MyPyStub keeps backups in case the AI loses its mind or gets something wrong. This is handy because the AIs are trained on obsolete versions of Toga and introduce errors as a result.

This test case worked remarkably well likely because it’s a well worn path with many good examples already.

I’ve now added Gemini’s example to the app and added a reference to the conversation so you can see how it grew.

See <https://share.gemini.google/3vX0hm0dyadO>

I’m advised by others that I need to start to think bigger and this is definitely happening. I’m appreciating for things that I care less about that AI is good enough to let run hands free. I’m not sure I’d release this to the App Store (but with my framework I arguably could) but it’s certainly going to stay living on my phone.

🚗
