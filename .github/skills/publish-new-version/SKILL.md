---
name: publish-new-version
description: Use this skill to publish a new version of the Training Analyser
---

Skill for creating a new version:

Important: do not git push in this skill!

Copy the .jar file from ../../TrainingAnalyser/target/TrainingAnalyser-v....jar to the assets folder
In index.html: replace the version numbers on lines 23 and 35
Validate that the release notes of the new verison are at the bottom of index.html. If not, ask
Git commit the changes with message "New version v....", but do not push yet. Commit everything in one commit, including the .jar file and index.html changes.
