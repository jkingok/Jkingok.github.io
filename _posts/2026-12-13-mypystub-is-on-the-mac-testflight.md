---
layout: post
date: 2026-12-13 15:33:08 +0800
title: MyPyStub is on the Mac (TestFlight)
categories:
- diary
image: assets/img/posts/2026-12-13-mypystub-is-on-the-mac-testflight.png
---
So my inevitable crawl to practicing maintaining cross-platform apps continues with the next obvious target (given that I started with iOS then Android) of macOS.

Having noted jealously that other TestFlights were able to offer iOS and macOS under the same app identity, I wanted that for MyPyStub - my Python script execution environment app - too.

The major reason was also that Apple was automatically allowing the iPad app to work on macOS Apple Silicon anyway, but in some ways it’s a bit broken. I recently identified that there are some flaws to be fixed there - toga is not tested well (at all?) in this use case, which I’d like to work on, so the solution for now was to put the macOS version (that Briefcase and toga effectively gave me “for free” anyway) on TestFlight too.

There are some limitations though - a TestFlight version is App Store-like meaning it is sandboxed and so some features of the desktop version (that were slightly broken too) aren’t allowed, such as using the system Python. I also haven’t built for Intel because Apple soon will ignore it for the store and so have some Python packages. To use those you’d need to download and build from source yourself (I’m not packaging outside the store yet).

But you get a faithful and more functional representation, if a little uglier, version (and you still get to choose via the TestFlight for Mac app - one version at a time).

The same TestFlight link as before works (my goal was seamless) and if you already signed up then simply open TestFlight on your Mac and switch over.

<https://testflight.apple.com/join/Px1Gkb4k>

I will absolutely take issues onboard via GitHub. That’s how you steer what’s next, because the base feature set it pretty locked down now…

💻
