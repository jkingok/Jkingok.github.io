---
layout: post
date: 2026-12-13 20:13:51 +0800
title: Re-mapping a 2010 Prado's factory nav from OpenStreetMap
categories:
- diary
image: assets/img/posts/2026-12-13-re-mapping-a-2010-prados-factory-nav-from-openstre.png
---
I just said I was getting AI to do bigger things for me. Here is by far the biggest and most daring I have done to date:

## Why bother

*In 2025 we decided to look for a robust and reliable and somewhat economical vehicle. The infotainment experience was secondary to the engine. Most modern car infotainment systems reportedly have “gremlins” and are too tightly integrated with the functions of the car and can’t easily be replaced. In a fit of good forward planning we ended up with a petrol 2010 Toyota LandCruiser Prado. It happens to be in the Kakadu trim spec which means it had a nicer than usual for the time infotainment system with built-in maps.*

*However those built-in maps were from 2015, and for Perth that leaves a lot of empty spaces where there are now suburbs. Even purchasing maps, which as of today you cannot, was $100s just to get to 2017.*

*The solution, prior to AI, was to bolt a CarPlay display to the windscreen. This is functional and offers many benefits but if like my partner you care more about the aesthetics and the integration then this was grating and could not last.*

We tried one of the head unit replacements but we found it intrusive and not comforting. We failed the DIY installation and returned it. We have heard of others with reasonable success but as such a niche model prices are high and we wanted to stay stock.

So as all of the AI reverse engineering proofs came out, I stumped up some money for Claude Code and set the goal of rewriting the maps for the car itself.

I started from the assumption that I’d have enough data to build from using the existing disc and copy protection would be limited to non-existent, and I had good confidence in the detail of OpenStreetMap in Australia.

I also near-fatefully assumed that the DVD was “just data” and surely I wouldn’t be risking bricking the car’s infotainment system without a spare! Turns out I was quite wrong there, but fortune favours the brave right?

## How the old system works&#32;

This car uses a DVD-based mapping system from Denso Japan, sharing it with other brands. The DVD must remain inserted though some caching occurs in RAM. The DVD contains a copy of firmware which theoretically could be updated or modified but I learned quickly to issue “do not touch” instructions here. The DVD laser can be fussy let alone the fact it is hard to buy blank discs these days (DVD-R works well and the maps for Australia fit in a single layer).

Historically maps were provided by Sensis/WhereIS before the responsibility fe to TomTom who promptly lost interest in the DVD (and SD) card mapping business with the rise of mobile phone mapping.

The car assumes you will buy a map and insert it in the drive. It preprocesses the map immediately assuming it to be perfect! It does not preview an install for you. It also assumes a disc is the same if the version hasn’t changed, this is something to watch out for later.

## A clean-room build from OSM

*I know there are others still driving these cars. I see them around and I read about them on forums. In fact I was able to get that 2017 DVD cheaply secondhand to use as another reference.*

However in order for that eventual sharing to be fair dealing we had to look back to a method of “upgrading” the maps leaving preferably zero TomTom-inspired content.

We do infer constraints from our interrogation of the factory discs. This was necessary because while the format, already examined extensively but mostly in read only form such as by ClubLexus and the KIWI Format Explorer tool, is open standards and documented (thank you Japan and thank you Internet Archive) just dumping the latest detailed map in full is too much for the car to handle!

Yes I manage to boot loop the infotainment system while driving! Thankfully the firmware was robust enough to both dig itself out of its own hole (reduce detail/zoom out) and we were moving so we got to a less problematic part of the map.

So we now have an OSM-based script solution that combines a factory disc image for the firmware with our own mapping which is a complete tear down and reassembly of the disc.

## The road to a working disc

The AI did most of the work here, brute forcing at a lot of steps. Claude Code is very much attached to test-driven and incremental development.

However there was hard limit and complexity here - I needed to find and limit the number of burns of DVDs to test. We’re up to disc “5G” now (Claude started to obfuscate the discs so the number didn’t seem so great).

We went through tests of making sure it would read the disc, we had locations without names or suburbs, we had a go making sure we wouldn’t overwhelm the car with detail again, we had roads in the wrong categories and disappearing, we had POIs wrong and disconnected from routing and last we had routing but not on every zoom.

So a lot of increments. We eventually found we had gone beyond what KIWI Format Explorer could reliably show so we had no choice but to do round trips with the car.

## Car testing

Good news, we’re using it for real now. It is limited for sure compared to modern solutions but it works. The major missing factor of course is speed limits and traffic. As it’s a DVD, it’s never going to get traffic. As for speed limits I had some ideas for getting them onto the map and I could explore modifying the firmware but I have to remember to quit while I’m ahead here. After all I do not have a spare infotainment unit here.

## Get it / contribute

Do you want this for your car?

The work that I’ve done was made to be shared - it literally is a responsibility of the licenses (thank you OpenStreetMap) and therefore the scripts are now on GitHub.

But don’t go thinking there’ll be simple DVD image. Unfortunately I’m going to be as cautious as I can here, while this platform is commercially abandoned (the evidence being that the official map store has been emptied), the liability of some random person crashing people’s head units would get attention.

So the repository has scripts that you can use to generate your own maps from scratch, and this is where you’d go if you have a different car. Or it has Releases which are also a script that copies files from your existing DVD (or one you found in an archive or drive somewhere), the result of which is a DVD you can burn.

The other path you can take is noting that I don’t drink coffee but you could buy me one and I can send you a disc.

For my disc to work in your car you must have a (based upon the official map store compatibility):

- Lexus CT, IS CG 95-08/12; IS NG 95-03/13; ES 95-08/13; GS 95-03/12; LS 95-09/12; RX 95-03/12
- Toyota Aurion 01-11, Camry 01-11; Land Cruiser 01-09; Prius 02-11, Prado 02-10

The test car is the Prado. This list was assembled from anything with PRODUCT: DENSO GENERIC D2 at <https://navshop.com.au>.

I would assume your car needs to be original Australian or NZ sold not imported and I have stripped (but could re-add on request) NZ from the maps currently.

## Warnings

The GPS in your car is integrated with many other features. It should be unlikely that, if your car is on the compatible list, irreversible damage would be done, but this is at your own risk. You certainly can at least overload the car and cause it to crash repeatedly. While this does not interfere with driving, it does impact cameras and other sensors and the audio including Bluetooth as well as the GPS. The good thing is I have seen my car act defensively automatically zooming out to reduce detail and the act of simply driving away from the area that caused the crash is often sufficient.

The best type of DVD to use is DVD-R. Luckily these are the easiest to find. I used Verbatim brand from Officeworks.

Once you have a test burn DVD go to your car. Start in accessory mode and go to the Info - Map Data option and eject the original disc. Upon inserting the new disc do not (from others experience!) try to abort the Processing step. If you disc has a bad burn it will eventually fail and you will be able to eject the map and return to factory. Do not turn off the car until you have seen the new map working, with new data (our data is visually distinct - it should be obvious) because if your disc is problematic your car infotainment will struggle to start next time and display a return to dealer message (which can be ignored as long as you can get the disc ejected).

Once the map data is loaded I strongly recommend doing some zooming and panning around to validate it and verify it doesn’t crash the infotainment. You will be in a different location or a different car to me (Prado in Perth) and so your car may behave differently. If you experience anything concerning try to note the GPS location and zoom level that triggered it and return to factory maps until it is fixed.

## Thanks

Some credit really goes to past effort on KIWI tools including the ClubLexus forum and the KIWI Format Explorer tool they shared.

And of course to OpenStreetMap and its peers like Geofabrik.de.&#32;

Some data was also used from WA and Australian Government open data sources. The DVD and GitHub includes credits and licenses.
