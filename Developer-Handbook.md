This guide introduces the Solid Watchparty project, a platform for shared media viewing experiences online. It emphasizes decentralized data management using SOLID Pods and Incremunica aggregators for enhanced privacy and scalability. The project is built with React, TailwindCSS, and Vite. This document covers the project's structure, technologies, and development guidelines.

## Getting Started

### Frontend
1. **Clone the Repository**
   ```
   git clone git@github.com:SolidLabResearch/solid-watch-party.git
   ```
2. **Navigate to directory**
   ```
   cd watchparty/solid-watchparty/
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

## Technology Stack

### Frontend Technologies
The frontend architecture for creating the interface uses a straight-forward, modern technology stack.
- The project utilizes [React](https://react.dev/) as framework, [Tailwind](https://tailwindcss.com/) for styling purposes, and [Vite](https://vitejs.dev/) for frontend tooling.

### Backend Technologies
The backend architecture is decentralized, using [SOLID](https://solidproject.org/) Pods, [SPARQL](https://www.w3.org/TR/sparql11-query/) queries and query engines such as [Communica](https://comunica.dev/docs/query/) and [Incremunica](https://www.npmjs.com/package/@incremunica/query-sparql-incremental).

## Data layout

The data for **solid-watchparty** is modelled in the following way:

![image](https://github.com/SolidLabResearch/solid-watch-party/assets/37975937/a05fa228-07ba-45fb-b8a4-50dfe0d96047)
Some points regarding this layout:
1. The creator of a watchparty stores all relevant information in his own pod, namely the *Host Pod*. If this creator also participates int the party, he himself also becomes an attendee.
2. At the moment specific storage locations are used, a user cannot yet modify these locations.
    - `MessageBox` and `Message` are stored in the attendee's pod under (single file per watchparty):
    ```
    {pod-url}/watchparty/myMessages/MSG{room-url}
    ```
    - `Room` and `Watching Event` are stored in the host pod under (one directory per watchparty):
    ```
    {pod-url}/watchparty/myRooms/{room-name}{creation-date}/room
    ```
   - Registrations for a room are saved under:
   ```
   {pod-url}/watchparty/myRooms/{room-name}{creation-date}/register
   ```


## Project Structure and Naming Conventions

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

### Naming Conventions Summary

- **JavaScript and JSX Files**:
  - React components and Pages in PascalCase (`App.jsx`), project-specific components prefixed with `SW` (`SWLoginButton.jsx`), and other JS files in camelCase (`config.js`).
- **CSS Files**:
  - Use kebab-case (e.g., `general.css`).
- **Service Files**:
  - SOLID Pod-related files with a `.solidservice.js` suffix.
- **Directories**:
  - Named in lowercase, hyphens for separation (e.g., `assets`, `services`).

This structure and naming convention ensure that each file and directory's purpose is easily identifiable, making the `Solid Watchparty` project navigable and easier to maintain for developers.
