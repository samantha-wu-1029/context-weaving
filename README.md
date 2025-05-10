# context-weaving

A comprehensive system designed for orchestrating complex agent workflows, managing secure identity services, and facilitating robust data integration across linked platforms.

Context-weaving acts as a centralized hub, allowing users to seamlessly chain workflows, securely manage service identities via certificates and JWTs, and integrate real-time data flow with external services.

## Features

- **Agent Workflow Orchestration:** Define, track, and manage multi-step agent workflows.
- **Secure Identity Management:** Implement robust systems for managing agent identities using JWT services and certificate generation.
- **External Data Integration:** Facilitate complex data communication and synchronization with linked platforms, demonstrated through integrations like Google Sheets.
- **Real-time Notifications:** Utilize optimized notification emitters (e.g., Redis integration) for instantaneous status updates.
- **Intuitive Agent Interaction:** Provide interactive user interfaces for workflow setup, sharing features, and search capabilities.
- **Modular Core Design:** Built on a decoupled architecture for maximum flexibility and extensibility.

## Architecture and Core Services

The system is divided into core services responsible for security, state management, and external communication:

**Identity and Security:**
Manages core authentication and security mechanisms, including secure JWT service implementations (`src/core/jwt_service.ts`) and dynamic certificate generation (`src/core/certificate_generator.ts`).

**Agent and Workflow Control:**
Provides hooks and tools for executing and chaining instructions, allowing for detailed step management (`src/core/run_step_hooks.ts`, `src/core/plugins.ts`).

**Data and Network:**
Handles interactions with external platforms and data flows, such as disconnecting external services and pushing notifications (`src/network/disconnect_google_sheets.ts`, `src/network/notification_redis_emitter.ts`).

**User Interface:**
Features integrated components for user experience, including feature toggles, search functionality, and visual timelines for workflow tracking.

## Setup Instructions

### Prerequisites

Before setting up the system, ensure you have the following installed:

- Node.js (required for TypeScript application runtime)
- Git (for cloning the repository)
- Terraform (if deploying infrastructure via associated configuration)

### Installation

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/samantha-wu-1029/context-weaving.git
   cd context-weaving
   ```

2. **Install Dependencies:**
   Install necessary npm/yarn dependencies for the core and UI functionalities.
   ```bash
   npm install
   ```

3. **Environment Setup (Contextual):**
   Follow the steps defined in `terraform_config.tf` to initialize and provision any required cloud infrastructure or external services defined by the project.

4. **Run Application:**
   Start the primary application flow (implementation depends on the entry point defined in `src/main.ts`).
   ```bash
   npm run dev
   ```

## Development

Contributions and bug reports are welcome. All component logic and user interactions are implemented using TypeScript and associated front-end components:

| Directory Path | Description |
| :--- | :--- |
| `src/features/` | Contains complex feature implementations (e.g., sharing logic, search functionality). |
| `src/core/` | Holds the fundamental, decoupled services (identity, debug sessions, plugins). |
| `src/ui/` | Houses all React/Vue-based UI components, including menubar, searchbars, and timeline elements. |
| `src/utils/` | Contains helper functions for localization (`i18n_utils.ts`) and data parsing. |

The project follows configuration managed by `test_config.ts` ensuring code quality and testing coverage.