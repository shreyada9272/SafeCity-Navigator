# SafeCity Navigator

**A Safety-Focused Navigation System**

## Overview

SafeCity Navigator is a safety-focused navigation system designed to help users find safer and shorter routes to their destinations. It considers factors such as distance, road lighting, crowd density, and safety levels to provide route suggestions with user safety as a priority.

The system also helps users locate nearby emergency facilities, such as police stations and hospitals.

## Key Features

- **Safe Route Navigation:** Suggests routes by considering both distance and safety factors.
- **Shortest Path Finding:** Uses graph-based algorithms to calculate suitable routes.
- **Safety-Based Route Selection:** Considers safety scores, road lighting, and crowd density while evaluating routes.
- **Night Mode:** Applies additional risk consideration to poorly lit roads.
- **Nearby Emergency Facilities:** Helps identify nearby police stations and hospitals.
- **SOS Feature:** Provides a simulated emergency assistance feature.
- **Trip History:** Maintains a record of previous navigation activities.
- **Undo and Redo:** Allows users to manage navigation actions using stack-based operations.

## Technologies Used

- HTML
- CSS
- JavaScript
- Data Structures and Algorithms

## Algorithms and Data Structures

- **Dijkstra's Algorithm:** Used for weighted route calculation based on distance and safety.
- **Breadth-First Search (BFS):** Used to find nearby emergency facilities.
- **Graph and Adjacency List:** Represents the road network and connections between locations.
- **Stack:** Used for emergency contact handling and undo/redo operations.
- **Linked List:** Used to maintain trip history.

## How Route Safety Is Calculated

The system evaluates road safety using factors such as:

- Safety score
- Street lighting
- Crowd density

These factors are combined to calculate an average safety score. A risk factor is then derived and used with the distance to calculate the route's safety weight.

During night mode, additional weight is applied to poorly lit roads.

## Limitations

- The SOS functionality is simulated and does not send real emergency alerts.
- Location, crowd density, and safety information use sample data.
- Real-time safety feeds and emergency-service integration are not currently implemented.

## Project Objective

The primary objective of SafeCity Navigator is to make navigation more safety-conscious by combining traditional route-finding techniques with safety-related factors, helping users make better-informed travel decisions.
