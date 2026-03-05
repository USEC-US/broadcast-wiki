---
title: Topics Covered
description: All the topics that will be (possibly) covered in this wiki. 
published: true
date: 2026-01-24T19:45:42.472Z
tags: 
editor: markdown
dateCreated: 2026-01-20T11:30:53.554Z
---

# Topics Covered

The list of topics and training paths covered in this wiki is provided below.

> **NOTE:** This website is updated on a **best-effort** basis.
>
> While we try to update this website as much as possible, some content may be outdated or missing from this list. Many of us in the club are students; therefore, we may not be able to update this website frequently.
{.is-warning}

> **DISCLAIMER:**
>
> This entire list of topics is subject to review. Content may be reconsidered, modified, or removed entirely depending on the current technology stack and club requirements.
{.is-info}

---

# Part I: The Core
**Target Audience:** All Members (Required)

## Section 1: Fundamentals of Esports Production

### Section Description
This section is designed to introduce new members to the culture, hierarchy, and physical infrastructure of a live esports broadcast. The content distinguishes the specific workflow of "Production" from general "Gaming," emphasizing the professional discipline required for live events. It covers the physical layer of the broadcast, including signal flow, cabling standards (HDMI/SDI), audio basics, and the "Run of Show" protocols.

### Section Goals
At the end of this section, members are able to:
* Distinguish the roles and responsibilities of the Producer, Technical Director, Observer, and Audio Engineer.
* Demonstrate professional communication etiquette on Discord and Intercom systems.
* Identify and troubleshoot common physical connection issues regarding Capture Cards and Cabling.
* Explain the concept of Signal Flow from the game PC to the streaming PC.
* **[Read Section Content](/production/core/fundamentals)**

---

# Part II: Production Operations
**Target Audience:** Media, Arts, and Creative Students
**Prerequisites:** Section 1

## Section 2.1: Switching and Mixing

### Section Description
This section covers the technical operation of vision mixing software, specifically OBS Studio and vMix. It focuses on the logic of scene composition, source management, and live switching. Members will learn how to manage inputs, configure basic overlays, and execute transitions during a high-pressure live match.

### Section Goals
At the end of this section, members are able to:
* Operate OBS Studio and vMix interfaces for basic scene switching.
* Manage audio levels in a live environment to prevent peaking or distortion.
* Execute the Instant Replay workflow to capture and playback game highlights.
* **[Read Section Content](/production/ops/switching)**

## Section 2.2: In-Game Observing

### Section Description
This section treats the in-game camera as a storytelling device. It moves beyond simply watching the game to actively directing the viewer's attention. The content analyzes game-specific mechanics (MOBA vs. FPS) to predict action and position the camera effectively.

### Section Goals
At the end of this section, members are able to:
* Apply storytelling principles to in-game camera movement.
* Demonstrate map awareness in MOBA titles (League of Legends) to anticipate team fights.
* Demonstrate crosshair placement and POV switching in FPS titles (Valorant/CS).
* **[Read Section Content](/production/ops/observing)**

---

# Part III: Broadcast Engineering
**Target Audience:** Computer Science & Science Students
**Prerequisites:** Section 1

## Section 3.1: Broadcast Graphics & Frontend Development

### Section Description
This section explores the intersection of Web Development and Broadcast Graphics. It moves away from static image files, teaching members how to use HTML, CSS, and JavaScript to create "Browser Sources" for dynamic overlays. The content emphasizes data binding and DOM manipulation to create scoreboards that react to user input.

### Section Goals
At the end of this section, members are able to:
* Explain why Browser Sources are preferred over static images for scoreboards.
* Build dynamic lower-thirds using standard web technologies.
* Integrate APIs to fetch external data for real-time display.
* **[Read Section Content](/production/engineering/graphics)**

## Section 3.2: Automation & Signal Processing

### Section Description
This section introduces backend scripting and automation to the production workflow. It covers the use of VB.NET for vMix scripting and Python for OBS control. Advanced topics include using Computer Vision (OCR) to extract game state data from video feeds where APIs are unavailable.

### Section Goals
At the end of this section, members are able to:
* Write vMix scripts (VB.NET) to automate complex scene transitions.
* Utilize Python libraries to remotely control OBS Studio.
* Apply OCR techniques to read game data (health, ammo, timers) from a video feed.
* **[Read Section Content](/production/engineering/automation)**

## Section 3.3: Infrastructure & Networking

### Section Description
This section covers the systems administration aspect of broadcasting. It focuses on self-hosting RTMP relays using Docker and NGINX, managing local network traffic via VLANs to separate production data from player data, and understanding the NDI (Network Device Interface) protocol.

### Section Goals
At the end of this section, members are able to:
* Deploy a self-hosted RTMP server using Docker.
* Configure NDI for low-latency video transmission over LAN.
* Analyze network bottlenecks and implement failover strategies.
* **[Read Section Content](/production/engineering/infrastructure)**

---

# Part IV: The Talent Track
**Target Audience:** Shoutcasters and Hosts
**Prerequisites:** Section 1

## Section 4: Broadcast Performance & Mic Discipline

### Section Description
This section focuses on the technical and structural aspects of Shoutcasting. It does not teach charisma, but rather the discipline of audio equipment usage and the structure of Play-by-Play versus Color Commentary. It emphasizes the collaboration between the Talent and the Production crew.

### Section Goals
At the end of this section, members are able to:
* Differentiate between Play-by-Play and Color Commentary roles.
* Demonstrate proper microphone technique to avoid plosives and distortion.
* Utilize the "Talkback" system to communicate with the Director during a live broadcast.
* Prepare "Caster Sheets" containing match stats and storylines.
* **[Read Section Content](/production/talent/fundamentals)**