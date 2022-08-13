# agent-pipeline-trace

System for automating agent workflows, pipeline tuning, and real-time status tracking.

## Overview

`agent-pipeline-trace` is a comprehensive platform designed to automate complex agent workflows, provide detailed pipeline tuning capabilities, and offer real-time status tracking across the entire execution lifecycle. This system centralizes data capture, performance monitoring, and real-time reporting to provide full observability into complex agent processes.

The repository integrates backend automation tools, infrastructure-as-code (Terraform/Docker), and a rich frontend experience built with TypeScript to visualize pipeline health and agent activities.

## Features

*   **Workflow Automation:** Facilitates the automation and orchestration of complex multi-step agent workflows.
*   **Pipeline Tuning:** Provides analysis tools (`pipeline_tuning_analysis.ts`, `system_analysis.ts`) to monitor, diagnose, and optimize pipeline performance.
*   **Real-time Status Tracking:** Generates continuous, real-time status updates for all agents and pipeline phases.
*   **Performance Event Monitoring:** Captures granular performance events (`performance_events.ts`) to facilitate detailed auditing and debugging.
*   **Agent Status Visualization:** Provides an interactive UI to visualize the current status of agents and operational steps (`agent_status_pill.tsx`).
*   **Data Import/Validation:** Includes services for data handling, input schema definitions, error capture, and external service communication.
*   **Infrastructure Management:** Supports defining and managing the underlying infrastructure using Terraform modules for reproducible deployment.

## Setup and Installation

### Prerequisites

*   Docker
*   Terraform CLI
*   Node.js (for frontend components)

### Installation Steps

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/kjabal1231/agent-pipeline-trace.git
    cd agent-pipeline-trace
    ```

2.  **Container Setup (Docker):**
    Use the provided `Dockerfile` to build and run the backend environment containers.
    ```bash
    docker build .
    # Example: Run dependent services if orchestration is implemented via Docker Compose or external scripts
    ```

3.  **Infrastructure Setup (Terraform):**
    The system is deployed via infrastructure definitions managed by Terraform modules.
    *Configure environment variables and state files accordingly.*
    *A typical deployment cycle involves running plan and apply commands defined in `terraform_plan` and `datadog_dashboard.tf`.*

4.  **Frontend Development:**
    Navigate to the `src/` directory to work with the agent and dashboard components.
    ```bash
    cd src
    # For local development setup (e.g., running a dev server)
    ```

## Repository Structure Highlights

*   **`src/`**: Contains the frontend logic, components, and primary driver scripts built in TypeScript, including visual tools and interactive elements (e.g., `landing_bento.tsx`, `agent_status_pill.tsx`, `e2e-package-zip.ts`).
*   **`src/` Core Logic**: Includes core services responsible for agent state management, expression rendering, prompt handling, logging exposure, and workflow orchestration (`flow_service.ts`, `skill_resolver.ts`, `agent_step.tsx`, `system_analysis.ts`).
*   **`terraform_module_documentation/`**: Documentation detailing the infrastructure deployment specifications.
*   **`src/mock_streams.ts`**: Facilitates testing and mock data injection for pipeline execution simulations.
*   **Infrastructure**: Managed via `Dockerfile` and `terraform_module_documentation`, ensuring reproducibility of the overall pipeline environment.