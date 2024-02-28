#  SOLID-WATCHPARTY DEVELOPER HANDBOOK :scroll:

This guide introduces the Solid Watchparty project, a platform for shared media viewing experiences online. It emphasizes decentralized data management using SOLID Pods and Incremunica aggregators for enhanced privacy and scalability. Built with React, TailwindCSS, and Vite, the project aims for a responsive and user-centric interface. This document covers the project's structure, technologies, and development guidelines, serving as a key resource for contributors and developers.

## Getting Started

### Frontend
1. **Clone the Repository**
   ```
   git clone https://gitlab.ilabt.imec.be/maavdnbr/watch-party.git
   ```
2. **Install Dependencies**
   ```
   npm install
   ```
3. **Run the Development Server**
   ```
   npm run dev
   ```
### Backend
It is recommended to use the **Community Solid Server (CSS)** as backend while developing.
More information is available on the [css github page](https://github.com/CommunitySolidServer/CommunitySolidServer).

:warning: *At the moment the css must be ran in unsafe mode as not all privacy features are implemented yet!*

## Technology Stack

Our technology stack consists out of two parts: frontend technologies and backend technologies.

### Frontend Technologies
The frontend architecture for creating the interface uses a straight-forward, modern technology stack.
- The project utilizes **React** for as UI framework, **TailwindCSS** for styling purposes, and **Vite** for frontend tooling.
- It’s structured to promote modular development and ease of component reuse.

### Backend Technologies
The backend architecture is decentralized, leveraging SOLID Pods and Incremunica aggregators. The technologies we use to accomplish this are the following:

- **SOLID Pods Integration**: SOLID Pods represent the backbone of our data storage strategy. These user-controlled storage spaces allow for a high degree of personal data management and privacy. Each user's data is stored in their respective Pod, which the application accesses as needed. This approach aligns with modern data privacy standards, granting users full control over their data.

- **Incremunica Aggregators**: To efficiently manage and process data from the decentralized SOLID Pods, the project utilizes Incremunica aggregators. These tools are adept at pulling together data from various Pods, enabling effective data processing and aggregation. This is particularly crucial for features that require real-time data handling or involve complex data queries.

- **Inrupt Client Libraries**: The Inrupt Client Libraries in the solid-watchparty project simplify interactions with SOLID Pods, providing easy-to-use APIs for accessing and managing decentralized data. This ensures secure, efficient communication with user data stores, crucial for the project's privacy-focused, decentralized architecture.

Important Considerations concerning the decentralized nature:
- **Decentralized Architecture Benefits**: By adopting this decentralized backend model, `solid-watchparty` enhances user privacy, data security, and overall application resilience. It moves away from traditional centralized data storage systems, reducing risks associated with single points of failure and data breaches.

- **Development Considerations**: When developing new features or maintaining existing ones, it's important for developers to understand and embrace this decentralized nature. This includes ensuring that interactions with SOLID Pods and Incremunica aggregators are optimized for performance, security, and compatibility with the decentralized structure.

- **Future Scalability and Performance**: The decentralized nature of the backend not only supports current operational requirements but also lays the foundation for scalable future enhancements. As the user base grows and data interactions become more complex, this architecture will allow for scalable expansions without compromising on performance or user privacy.

This backend setup is a critical part of the `solid-watchparty` project, enabling it to handle data in a way that is both user-centric and efficient. Developers should keep this decentralized architecture in mind to ensure that the application remains robust, secure, and true to its privacy-focused ethos.

## Data layout

The data for **solid-watchparty** is modelled in the following way:


![data-layout](uploads/4cede01d766065d0427af0ac818a7052/data-layout.png)
Some points regarding this layout:
1. The creator of a watchparty stores all relevant information in his own pod, namely the *Host Pod*. If this creator also participates int the party, he himself also becomes an attendee.
2. At the moment specific storage locations are used, a user cannot yet modify these locations.
    - `MessageBox` and `Message` are stored in the attendee's pod under (single file per watchparty):
    ```
    {pod-url}/watchparty/myMessages/MSG{room-url}
    ```
    - `Room` and `Watching Event` are stored in the host pod under (single file per watchparty):
    ```
    {pod-url}/watchparty/myRooms/{room-name}{creation-date}
    ```

*:warning: This layout is still very much in evolution, especially the `Room`, `Watching Event` and `Movie` structures.*

### Modelling with existing onthologies
For modelling this with existing onthologies, we exclusively make use of [schema.org](https://schema.org). This modelling is done in the following way:
![data-layout-schema](uploads/90da9d87f9954b7f415fbf27fe209ee3/data-layout-schema.png)
Note that this is a one-to-one mapping to our preferred data layout.

## Project Structure and Naming Conventions

The `Solid Watchparty` project is meticulously organized with a clear and consistent naming convention to enhance code readability and maintainability:

### Directory overview

#### Root Directory (`./`)
- **Configuration Files**:
  - `.editorconfig`: Ensures consistent coding styles across various editors.
- **Main Project Folder** (`solid-watchparty/`):
  - The central hub containing all the source files and subdirectories.

#### Main Project Directory (`solid-watchparty/`)
- **Configuration Files**:
  - Specific files for tools (`.eslintrc.cjs`, `postcss.config.js`, `tailwind.config.js`, `vite.config.js`) guide the project setup.
- **Package Files**:
  - `package.json` and `package-lock.json` for npm, `yarn.lock` for Yarn handle dependency management.
- **Entry Points**:
  - `index.html` as the main HTML file and `main.jsx` for JavaScript entry.
- **Source Code** (`src/`):
  - Central code repository, including React components (`App.jsx`), configuration (`config.js`), and various specialized subdirectories:
    - `assets/`: Static assets like images and fonts.
    - `components/`: React components, named in PascalCase or prefixed with `SW` for project-specific components (e.g., `SWNavbar.jsx`).
    - `pages/`: Contains individual page components, aiding in routing and page structure.
    - `services/`: Service logic files, particularly those handling SOLID Pod operations (e.g., `message.solidservice.js`).
    - `styles/`: Styling files, following kebab-case naming (e.g., `general.css`).
    - `utils/`: Utility functions and helpers, named in camelCase.
- **Public Assets** (`public/`):
  - For publicly accessible assets.

## Naming Conventions Summary

- **JavaScript and JSX Files**:
  - React components and Pages in PascalCase (`App.jsx`), project-specific components prefixed with `SW` (`SWLoginButton.jsx`), and other JS files in camelCase (`config.js`).
- **CSS Files**:
  - Use kebab-case (e.g., `general.css`).
- **Service Files**:
  - SOLID Pod-related files with a `.solidservice.js` suffix.
- **Directories**:
  - Named in lowercase, hyphens for separation (e.g., `assets`, `services`).

This structure and naming convention ensure that each file and directory's purpose is easily identifiable, making the `Solid Watchparty` project navigable and easier to maintain for developers.
