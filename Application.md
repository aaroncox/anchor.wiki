## Application Structure

- Electron Processes
  - Main Process (`/app/main/main.dev.js`): The main electron app.
  - Tray (`/app/main/tray`): The system tray icon and event handlers.
  - Browser Window(s)
    - Anchor (`/app/main/anchor`): Prompt for `steem://` protocol links.
    - Manager (`/app/main/manager`): Configuration, settings, and account management.
    - Menu (`/app/main/menu`): Quick access menu when clicking on system tray icon.
- ReactJS Renderer Processes
  - Anchor (`/app/renderer/anchor`)
  - Manager (`/app/renderer/manager`)
  - Menu (`/app/renderer/menu`)

    
