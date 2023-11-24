Overview
Project Setup: The project is bootstrapped with [Create React App](https://github.com/facebook/create-react-app), as mentioned in the [README.md](https://github.com/MLRG-CEFET-RJ/tais/blob/vini-branch/README.md).
Main Technologies: React, Material UI, Leaflet for maps, and Axios for API requests.
Key Components
App Component ([App.tsx](https://github.com/MLRG-CEFET-RJ/tais/blob/vini-branch/src/App.tsx)): Serves as the root component, wrapping the Header and MainContent components.
Header Component ([index.tsx](https://github.com/MLRG-CEFET-RJ/tais/blob/vini-branch/src/components/Header/index.tsx)): Displays the application's header with styling and layout.
MainContent Component ([index.tsx](https://github.com/MLRG-CEFET-RJ/tais/blob/vini-branch/src/components/MainContent/index.tsx)): Central part of the application, integrating various subcomponents like MapContainer, Heatmap, and FilterSection.
FilterSection Component ([FilterSection.tsx](https://github.com/MLRG-CEFET-RJ/tais/blob/vini-branch/src/components/MainContent/components/FilterSection.tsx)): Allows users to filter maritime traffic data based on ship ID and name.
Heatmap Component ([index.tsx](https://github.com/MLRG-CEFET-RJ/tais/blob/vini-branch/src/components/MainContent/components/Heatmap/index.tsx)): Visualizes data in a heatmap format on the map.
TextField Component ([index.tsx](https://github.com/MLRG-CEFET-RJ/tais/blob/vini-branch/src/components/TextField/index.tsx)): Custom styled text field component for input.
Services and Types
API Service ([index.ts](https://github.com/MLRG-CEFET-RJ/tais/blob/vini-branch/src/services/index.ts)): Defines the Axios instance for API requests.
Type Definitions ([index.ts](https://github.com/MLRG-CEFET-RJ/tais/blob/vini-branch/src/types/index.ts)): Contains type definitions for ship data and API responses.
Additional Information
Scripts: The project includes standard scripts like npm start, npm test, npm run build, and npm run eject, as outlined in the README.
Deployment and Customization: Instructions for deployment and customization are also provided in the README.
This repository is a comprehensive example of a modern React application with a focus on data visualization and user interaction.