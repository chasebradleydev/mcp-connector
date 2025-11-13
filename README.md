# Backstop CRM MCP Connector (v1)

This repository contains the enterprise-grade starter kit and solution design for the **Backstop CRM Model Context Protocol (MCP) Connector**.

The primary objective of this project is to build a secure, scalable, and production-ready MCP server that acts as a bridge between the organization's ChatGPT Enterprise workspace and the Backstop CRM API. This v1 connector will provide read-only access to key CRM data, enabling users to query accounts, contacts, and activities using natural language.

-----

## Project Overview

**Status:** Milestone 1 - In Progress  
**Timeline:** 6 weeks (Week 1 in progress)  
**Scope:** Read-only access to 7 core CRM entities via MCP tools

-----

## Core Architecture & Technical Stack

This solution is designed as a secure, stateless, and scalable microservice deployed on the Azure App Platform [1], adhering to enterprise best practices.

| Component | Technology / Service | Purpose |
| :--- | :--- | :--- |
| **Application** | Python 3.11+, FastAPI, Uvicorn | High-performance, async web framework for the MCP server.[1] |
| **Compute** | Azure App Service (for Containers) | Secure, scalable, and managed hosting for the Dockerized application.[1, 2] |
| **Security Facade** | Azure API Management | Provides security, request throttling, and a stable front-end for the API.[1] |
| **Secret Management** | Azure Key Vault | Secure, centralized storage for all credentials (e.g., Backstop API keys).[3, 1] |
| **State & Caching** | Azure Cache for Redis | Manages per-user 24-hour Backstop tokens and provides a distributed cache.[4] |
| **CI/CD** | Docker & GitHub Actions | Automates the build, testing, and deployment of the containerized application.[5, 6] |
| **Monitoring** | Azure Monitor & Application Insights | Provides end-to-end distributed tracing, logging, and performance monitoring.[7, 8] |

-----

## Initial Project Structure

The repository is structured to support a scalable, layered architecture using FastAPI best practices. This separation of concerns simplifies development, testing, and long-term maintenance.

```
/backstop_mcp_server
├──.github/workflows/
│   └── deploy.yml           # GitHub Actions CI/CD pipeline [5, 6]
├──.dockerignore
├──.gitignore
├── Dockerfile                 # Multi-stage build for a minimal, secure production image [9]
├── README.md                  # Project documentation (this file)
├── requirements.txt           # Python dependencies
└── app/
    ├── __init__.py
    ├── main.py                # FastAPI app factory, startup/shutdown events, middleware
    ├── core/
    │   ├── __init__.py
    │   └── config.py          # Settings management (reads from env vars & Key Vault)
    ├── api/
    │   ├── __init__.py
    │   └── tools.py           # FastAPI routers defining the 7 MCP tool endpoints [1]
    ├── services/
    │   ├── __init__.py
    │   └── backstop_client.py # All logic for Backstop API calls, caching, & rate limiting
    ├── middleware/
    │   ├── __init__.py
    │   └── logging.py         # Audit logging middleware [10, 11, 12]
    └── models/
        ├── __init__.py
        └── schemas.py         # Pydantic models for tool I/O and data transformation [13, 14]
```

-----

## Project Milestones & Roadmap

This project follows a 6-week development timeline with four distinct milestones:

### Milestone 1: Feasibility & Planning (Week 1) — *In Progress*

Establish the foundational architecture and refined technical plan that will guide the next five weeks of development.

**Key Deliverables:**

  * Review Backstop API Documentation
  * Confirm Authentication Approach (OAuth 2.1 + Token)
  * Finalize Tool List & Technical Architecture
  * Planning and Project Setup (Azure and Git)
  * Define the seven (7) core read-only tools for v1

### Milestone 2: Prototype Build (Weeks 2-3)

Build a functional prototype with mocked data to enable early testing and validation.

**Key Deliverables:**

  * Implement core FastAPI server and MCP tool definitions (`/api/tools.py`)
  * Develop mocked data responses for all 7 tools to enable parallel UI testing
  * Implement core authentication stubs for the "Identity Bridge" logic
  * Define data schemas for UI alignment
  * Conduct internal review and testing of the prototype

### Milestone 3: Integration & Testing (Weeks 4-5)

Connect to live Backstop API and implement production-grade features.

**Key Deliverables:**

  * Connect the service to the live Backstop API (`/services/backstop_client.py`)
  * Implement and test distributed rate limiting and caching logic with Redis
  * Integrate with Azure Key Vault using Managed Identity
  * Conduct internal user testing with live data
  * Collect user feedback and make necessary adjustments

### Milestone 4: Deployment & Documentation (Week 6)

Deploy to production and finalize all documentation.

**Key Deliverables:**

  * Deploy to Azure App Service with finalized `deploy.yml` CI/CD pipeline
  * Register the production MCP server with the ChatGPT Enterprise workspace[15]
  * Prepare final documentation
  * Conduct demo and final end-to-end testing

-----

## Key Integrations & Service Design (v1)

This section details the technical specifications for the v1 implementation.

### 1\. v1 Read-Only Tools

The server will expose the following seven (7) read-only tools as defined in the project scope [1]:

  * `search_accounts`
  * `get_account_details`
  * `list_contacts`
  * `list_activities`
  * `list_opportunities`
  * `list_relationships`
  * `list_products_vehicles`

### 2\. Authentication (Dual-Domain)

Security is managed via a two-domain "Identity Bridge" to enforce per-user permissions:

  * **Domain 1 (User $\rightarrow$ Server):** ChatGPT authenticates the user to our MCP server using the **OAuth 2.1** flow.[16, 17] Our server receives a JWT validating the user's identity.
  * **Domain 2 (Server $\rightarrow$ CRM):** Our server uses the validated user's identity to retrieve their specific **24-hour Backstop API token** from the Redis session store.[1] All subsequent calls to the Backstop API are made using this per-user token, which naturally enforces that user's specific CRM permissions.[18]

### 3\. Rate Limiting

To comply with the **100 requests/minute** limit [1], we will implement a global, distributed rate limiter using Azure Cache for Redis. This ensures that even when the App Service scales to multiple instances, the outbound request limit is never breached.[19, 20]

### 4\. Security & Logging

  * **Credentials:** All secrets (Backstop API keys, Redis passwords) will be stored in **Azure Key Vault** and accessed at runtime by the App Service's **Managed Identity**.[3] This "passwordless" approach means no secrets are ever stored in code or environment variables.
  * **Transport:** All traffic will be secured with HTTPS, managed by Azure App Service and API Management.[21, 22, 1]
  * **Auditing:** A custom FastAPI middleware will log every API call, capturing the `user_id`, `timestamp`, `endpoint_called`, and `status_code` to Azure Monitor for compliance and debugging.[10, 11, 1, 12]

-----

## Recommendations for Enterprise-Grade Deployment

Based on the initial project document, we recommend two key refinements to ensure the solution is scalable, secure, and resilient in a production environment.

### 1\. Refinement: Use Redis for Session & Cache Storage

  * **Initial Plan:** "basic in-memory caching" and "per-user session storage".[1]
  * **Challenge:** An in-memory approach will not work in a modern cloud environment. Azure App Service runs stateless containers; if the app scales to multiple instances, an in-memory token on Instance A will not be available to Instance B. Furthermore, all in-memory state is lost every time the container restarts.
  * **Recommended Solution:** We will leverage **Azure Cache for Redis** to manage all application state. This is critical for three reasons:
    1.  **Distributed Session State:** It provides a central, persistent store for the 24-hour per-user Backstop tokens, accessible from any container instance.[23, 24, 25]
    2.  **Centralized Rate Limiting:** It provides the shared counter needed to enforce the global 100 req/min limit across all scaled instances.[26, 19]
    3.  **Performance Caching:** It provides a distributed cache for read-heavy, non-volatile CRM data, reducing redundant API calls and protecting the rate limit.[4, 27]

### 2\. Refinement: Implement "Passwordless" Security

  * **Initial Plan:** "secrets must be stored securely (e.g., Azure)".[1]
  * **Recommended Solution:** We will go beyond just *storing* secrets and implement a **"passwordless"** architecture.
  * **Implementation:** The Azure App Service itself will be assigned a **Managed Identity** by Azure Active Directory. We will then grant this *identity* (not a person or a service principal) "read" access to secrets in Azure Key Vault. The FastAPI application will use the `azure-identity` library to authenticate to Key Vault using its own managed identity, requiring zero hardcoded secrets.[3] This is the gold standard for cloud security.