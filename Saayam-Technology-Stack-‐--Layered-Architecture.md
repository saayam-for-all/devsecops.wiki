### Following is the proposed Saayam Technology Stack - Layered Architecture 
<img width="644" height="248" alt="Saayam Technology Stack - Layered Architecture  drawio" src="https://github.com/user-attachments/assets/2d22c8c2-041f-4230-b7ba-67671e0af909" />

## Saayam Layered Architecture Overview
This section explains each layer of the Saayam technology stack. Click to expand a layer for more details.

<details>
<summary><strong>Client Layer – Web & Mobile</strong></summary>

- Web application built using **React**
- Mobile applications built using **React Native**
- Used by requestors, volunteers, and administrators
- Clients never access databases or services directly
- All interactions go through the API layer
</details>

<details>
<summary><strong>API Layer – Single Point of Entry</strong></summary>

- Serves as the single entry point for all clients and integrations
- Handles authentication and authorization
- Performs request validation and routing
- Enforces security and access policies
- Decouples clients from backend service implementations
</details>

<details>
<summary><strong>Service Layer – Core Business Services</strong></summary>

- Request Service (Java): Manages help request lifecycle
- Volunteer Service (Java): Manages volunteer profiles and availability
- Geo-spatial Service (Python): Matches requests with nearby volunteers
- Communications Service (Python): Notifications and messaging
- Data Service (Python): Analytics and reporting data processing
- Generative AI Service (Python): Intelligent assistance and categorization

Each service is independently deployable and scalable.
</details>

<details>
<summary><strong>Data Layer – Databases</strong></summary>

- Acts as the source of truth for all persistent data
- Supports transactional workloads
- Provides data for analytics and reporting
- Schema changes can impact all upper layers
</details>


