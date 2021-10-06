# Technical Design Document
# [Incremental Game]

***

## Content Version History
Time       | Ver    | Author                                     | Changes
-----      |-----   | -------------------------------------------|--------
04-10-2021 | [v0.1](https://github.com/deutandev/incremental-game-firebase/releases/tag/v0.1)   | [Andika WFA](https://github.com/deutandev) | Base gameplay
04-10-2021 | [v0.1.1](https://github.com/deutandev/incremental-game-firebase/releases/tag/v0.1.1) | [Andika WFA](https://github.com/deutandev) | Add feature: Local storage save/load
04-10-2021 | [v0.1.2](https://github.com/deutandev/incremental-game-firebase/releases/tag/v0.1.2) | [Andika WFA](https://github.com/deutandev) | Add feature: Cloud storage save/load with firebase


## Table of Content
[Content version history](#content-version-history)  
[Table of Content](#table-of-content)  
1. [Introduction](1-Introduction)  
    1.1 [Purpose & Objective](1-Introduction#11-purpose--objective)  
    1.2 [Project Scope](1-Introduction#12-project-scope)  
2. [Technical Overview](2-Technical-Overview)  
    2.1 [Target System Requirements](2-Technical-Overview#21-target-system-requirements)  
    2.2 [Tools Used](2-Technical-Overview#22-tools-used)  
    2.3 [Engines & Middleware](2-Technical-Overview#23-engines--middleware)  
    2.4 [File Format](2-Technical-Overview#23-file-format)  
    2.5 [Technical Code](2-Technical-Overview#23-technical-code)  
3. [Technical Feature](3-Technical-Feature)  
    3.1 [Tap to Collect Gold](3-Technical-Feature#technical-feature)  
    3.2 [Auto Collect Gold](3-Technical-Feature#technical-feature)  
    3.3 [Unlock Resource](3-Technical-Feature#unlock-resource)  
    3.4 [Upgrade Level Resource](3-Technical-Feature#technical-feature)  
    3.5 [Achievement](3-Technical-Feature#achievement)  
    3.6 [Local Save Game](3-Technical-Feature#local-save-game)  
    3.7 [Cloud Save Game](3-Technical-Feature#cloud-save-game)
4. [Technical Design](4-Technical-Design)  
    <!-- 4.1 System Architecture   -->
    4.1 [Class Diagram](4-Technical-Design)  
    4.2 [Database Diagram](4-Technical-Design)  
5. [Administrative Data](5-Administrative-Data)  
    5.1 [Server](5-Administrative-Data#server)  
    5.2 [Database](5-Administrative-Data#database)  
    <!-- 5.3 [Other]()   -->
<!-- 6. Reusable Codes  
    6.1 FB Module  
    6.2 Blablabla Module -->
6. [Other Notes](6-Other-Notes)
