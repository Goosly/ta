---
name: publish-new-version
description: Use this skill to publish a new version of the Training Analyser
---

Skill for creating a new version:

Copy the .jar file from ../../TrainingAnalyser/target/TrainingAnalyser-v....jar to the assets folder
In index.html: replace the version numbers on lines 23 and 35
Validate that the release notes of the new verison are at the bottom of index.html. If not, ask
Commit the changes to git with message "New version v...."
