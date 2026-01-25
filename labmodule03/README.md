# Programming Digital Twins

## Lab Module 03 README.md

Be sure to implement all the requirements listed at [PDT-INF-03-001 - Lab Module 03](https://github.com/programming-digital-twins/pdt-exercise-tasks/issues/11).


### Description

INSTRUCTIONS: Describe, in your own words, the high-level functionality of this lab module by answering the questions listed below.

What does your implementation do? 

This implementation creates the Unity Environment in Unity in the digital twins app. It loads in the LabBenchStudio Packages, changes the game scene and player from the default scene to the digital twin specific scene, and places in a power generation system prefab from the package.

How does your implementation work?

The implementation works by cloning the git repo for the lbs package and importing into unity, which enables prefab assets to be added to the world. The implementation also has a new folder called DemoDigitalTwins which now holds the playground and lighting settings. The implementaion ultimately combines Unity with the lab bench studios assets and prefabs to create a playable 3rd person world with a working power generation system.

### Design Diagram(s)

INSTRUCTIONS: Include one or more design diagram(s) representing your solution.


### Specific Features

INSTRUCTIONS: List the specific features implemented (or integrated) as part of this lab module. Preface each with either 'EDA' (for the Edge Device App) or 'DTA' (for the Digital Twin App). Keep each feature as concise as possible - e.g., 'EDA: Connects to MQTT broker' or 'DTA: Consumes EDA telemetry via MQTT'.

- Set DTA scene to digital twin player + scene
- Contains LabBenchStudios Digital twin package
- Renders and runs a power generation system from package prefab
- Patches compile error by removing unused and unrecognized using search line from lbs script \


EOF.
