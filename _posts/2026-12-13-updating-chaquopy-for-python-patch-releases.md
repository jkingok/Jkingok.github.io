---
layout: post
date: 2026-12-13 09:50:37 +0800
title: Updating Chaquopy for Python patch releases
categories:
- diary
image: assets/img/posts/2026-12-13-updating-chaquopy-for-python-patch-releases.png
---

**Chaquopy** (pronounced “*chacko-pie*”) is an essential part of the infrastructure of a Python Android app and its releases determine what Python version your app uses.

However naturally as a community project it can lag behind patch releases of Python. These days lagging behind these releases makes people uncomfortable and I personally want symmetry between the versions of my apps (iOS gets these rapidly).

So I explored how I could surgically in a minimal effort get the newest version via Chaquopy into my app.

**Notice I am explicitly talking about patch (.z) releases of Python. **New stable (x.y) releases should be vetted and tested through the proper Chaquopy testing as there are likely features of Python that *need verification*.

All we need to do is rebuild Python according to Chaquopy’s existing recipe and then update Chaquopy’s lookup table to find the right patch release. Chaquopy also patches the Python source code until fixes for Android are adopted upstream, so we might need to delete a patch or two as we go. Then we publish our extra bits only to a local Maven repository and point our Briefcase app at it in addition to the normal repositories.

So that’s the formula, now let’s see it in practice, but first a warning - this is ** not supported by the Chaquopy maintainers **until a PR is landed.

## The process

**The current Chaquopy 17.2.0 release delivers Python 3.15.0, however 3.15.3 is now current. **We make the following changes and run the following commands:

Clone the <https://github.com/chaquo/chaquopy> repository and checkout/branch from the 17.2.0 tag.

_If you just want the changes already made, clone instead from <https://github.com/jkingok/chaquo-chaquopy/tree/python-patches> and then follow the build steps only._

The first step is to make Python runtimes for the new versions.

### Update the targets

This step requires the Android SDK, and while Briefcase provides this too, it doesn't quite have the layout that Chaquopy expects, so I also have Android Studio installed and up-to-date.

You also need the Python version that you are building, because you might build multiple versions. I use the **uv** tool to manage this.

There is a change required to the Chaquopy build script first. Chaquopy patches Python with fixes that are already upstreamed. **CPython** has merged the "mimalloc" change into later versions of 3.13, 3.14 and 3.15. So we edit **target/python/build.sh**, as already hinted at by the helpful TODO:

```plain
 # https://github.com/python/cpython/pull/158530
-# TODO: reduce to `-eq 313` once this is released in newer Python versions.
-if [ $version_int -ge 313 ]; then
+if [ $version_int -eq 313 ]; then
     patches+=" mimalloc"
 fi
```

With that done we can build the runtime. This command builds the complete set but you could equally build just one (e.g. 3.15):

```
( cd target/python && for I in 11 12 13 14 15; do env ANDROID_HOME=$HOME/Library/Android/sdk uv run --python 3.$I ./build-and-package.sh 3.$I; done )
```

However Chaquopy won't know to find these newer versions until we update the Gradle plugin.

### Update the Gradle plugin

Now we tell Chaquopy that the newer versions exist. Edit **product/buildSrc/src/main/java/com/chaquo/python/internal/Common.java**, changing the PYTHON\_VERSIONS map:

```plain
-        PYTHON_VERSIONS.put("3.11.17", "0");
-        PYTHON_VERSIONS.put("3.12.15", "0");
-        PYTHON_VERSIONS.put("3.13.16", "0");
-        PYTHON_VERSIONS.put("3.14.8", "0");
-        PYTHON_VERSIONS.put("3.15.0", "0");
+        PYTHON_VERSIONS.put("3.11.18", "0");
+        PYTHON_VERSIONS.put("3.12.16", "0");
+        PYTHON_VERSIONS.put("3.13.18", "0");
+        PYTHON_VERSIONS.put("3.14.11", "0");
+        PYTHON_VERSIONS.put("3.15.3", "0");
```

This will cause Chaquopy to look for the latest patch releases.

For this build we need a Java JDK on the computer, and while Briefcase provides one for Android, Chaquopy instructs you to use an *older* one instead (else you get a compileGroovy error). *But not as old as Chaquopy suggests - ****I used zulu@11 from Homebrew, not zulu@8.***

```
env JAVA_HOME=/Library/Java/JavaVirtualMachines/zulu-11.jdk/Contents/Home ANDROID_HOME=$HOME/Library/Android/sdk ./gradlew gradle:publish
```

Lastly we need to point your code at the new Chaquopy source.

### Point Briefcase at the local Maven

This is where things get complicated, especially with the latest Briefcase 0.4.8 which is smarter than before.

Briefcase doesn't yet give us a hook that we need to tell Maven to use our local Chaquopy, so we **separate** our create and build steps, but the latest Briefcase *might* notice something and ask to re-create. If you use this approach you will need to refuse that re-generation.

How to change your project will depend on your situation, but you can follow the <https://github.com/jkingok/mypystub/blob/main/scripts/patch_chaquopy.py> script that I made.

The process becomes roughly:

```
briefcase create android && scripts/patch_chaquopy.py && briefcase build android
```

## Does it work?

Well yeah, it seems to. All released versions of **MyPyStub** on Android are consuming the latest release this way, but **doing it this way is absolutely not supported by the Chaquopy maintainers. **This advice is unofficial until a PR is accepted.
