# VPC Field Guide

An interactive learning guide to Amazon VPC and AWS networking. Follow animated, step-by-step traffic flows to see how network components work together, then practise applying the concepts to common architecture scenarios.

## Features

- **68 lessons** covering core VPC concepts and scenario-based practice.
- **Topic-specific simulations** that animate request and response paths instead of repeating one generic diagram.
- **Step explanations** that describe what happens at each point in a network flow.
- **Optional voice narration** using your browser's speech synthesis.
- **Light and dark themes**, lesson search, category navigation, and course progress.
- **Scenario exercises** for architecture design, subnet routing, NAT, private connectivity, network security, and administration access.
- **Responsive layout** for desktop and mobile screens.

The simulations are educational illustrations. They do not connect to AWS or create AWS resources.

## Topics

- VPC fundamentals
- Subnets
- Routing and internet connectivity
- VPC security
- VPC connectivity
- Hybrid networking
- Network interfaces and DNS
- Load balancing
- Monitoring and troubleshooting
- Scenario-based practice

## Run locally

This is a static site: there are no dependencies, build steps, or package installs.

1. Clone the repository and open its folder.
2. Open `index.html` in a modern browser.

Alternatively, start a local web server from the project folder:

```powershell
py -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Voice narration

Select the voice button in a lesson to enable or disable narration. Voice playback uses the browser's built-in Speech Synthesis API, so available voices and behavior depend on your browser and operating system.
