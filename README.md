# Automated Joiner-Mover-Leaver (JML) Lifecycle Lab

## Project Overview
End-to-end automated Identity and Access Management (IAM) Joiner-Mover-Leaver (JML) lifecycle workflow using Windows PowerShell and the Keycloak 26.6.0 Admin REST API.

## Architecture
![Jml-architecture-diagram.drawio](Diagrams/Jml-architecture-diagram.drawio.png)

## Lab Implementation Phases
- Phase 1: Service Account & API Authorization Setup (jml-automation-service, realm-admin, manage-users, realm-management audience mapper, kc-admin-api scope)
- Phase 2: Joiner - Provisioned user asmith (Alex Smith, Finance) via POST /admin/realms/Corp-Identity/users (201 Created)
- Phase 3: Mover - Automated role assignment of Jr IAM engineer via phase3-mover.ps1
- Phase 4: Leaver - Automated account disablement and session revocation via phase4-leaver.ps1

## Verification Screenshots
![Phase01-clientcapabilities](Screenshots/Phase01-clientcapabilities.png)
![Phase01-scopesandmappers](Screenshots/Phase01-scopesandmappers.png)
![Phase01-serviceaccountroles](Screenshots/Phase01-serviceaccountroles.png)
![Phase02-joinercreated](Screenshots/Phase02-joinercreated.png)
![Phase03-mover](Screenshots/Phase03-mover.png)
![Phase04-leaver](Screenshots/Phase04-leaver.png)
