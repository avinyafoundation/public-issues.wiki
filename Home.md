Welcome to the Avinya Foundation Technology Stack documentation.

This page contains architecture documents, and links to other repositories with relevant component documentation.


# Table of Contents

- [[Introduction|Introduction]]
- [[Technology|Technology]]
- [[Project Management|Project Management]]
- [[Data Model|Data Model]]

## Introduction

### Organization Structure

Explain the Foundation -> Academy model.

### School Functions

Describe the key functions of the technology systems, the domains they target, and how these each represent individual systems in the overall architecture.

### Domain Specific Applications

Links/Detail for each of the applications that have been developed.


## Technology

### Domain Model

Explain the technology behind our domain model, and the domain driven design used to compartmentalize each of these aspects.

### High-Level Technical Architecture

Explain the `database -> global-data -> backend-for-frontend -> frontend` architecture.

### Stack

Explain the technology stack (i.e. Ballerina, Choreo, Asgardeo, Dart, Flutter, Vercel, etc.)

### Version Control

Explain the version control heuristic, and how each of the repositories is set up. This includes the naming convention for the repositories.

### Cloud Infrastructure

Describe the cloud infrastructure we use to power the Avinya Stack, and how each of the components logically mapped and interact.


## Project Management

Overview of the project management system employed by the Technology Team at the Avinya Foundation.

### GitHub Projects

R&D project overview (link/copy project `README.md`).

### Architecture Planning

Direct links to each of the high level architecture tickets (in this repo).

### Deployment Architecture

Discuss how we manage deployments, and where to find the (pending) deployment management system.

## Data Model

### 10,000 ft Overview

Explain common data plane model

### Logical Roles and the `AvinyaType`

Explain the Avinya Types (in detail; use existing `Logical Roles` page to start).

### Global Data GraphQL API

Explain the motivation behind, and architecture of the GraphQL API.

### Database-to-Frontend Complete Data Flow

Explain how the Global Data API interacts with the database, and how, in turn, each of the BFF APIs interact with the Global Data API.

### Analysis Tools

Explain how Google Data Studio interacts with the database for dashboards.
