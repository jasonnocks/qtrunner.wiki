Was working on an Intro to TDD presentation for work. I wanted a simple RedBar/GreenBar style TestRunner for google-test. QTRunner seemed to nicely fit what I was looking for. --JasonNocks

Originally from QTRunner: code.google.com/p/qtrunner

Sadly, code.google.com is deprecated, so it was apparently exported to: http://github.com/grainiac/qtrunner

In what is labeled as version 0.3.0, found and fixed a couple of issues:
* Icons/images were missing. Found these at: http://qtrunner.googlecode.com/svn-history/images/
* There's some windows-specific code. Still need to re-test under Windows. IMHO, the platform-specific path code in Test::getTestFileName should not be necessary. Need to look into the root cause there.
* There were some build issues with Qt 5. Optionally, should verify that this still compiles with Qt 4. 

Command-line support might be nice so you could perhaps add this as a build-step.