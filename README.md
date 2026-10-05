[RUS](docs/README.ru.md)

## Running the project locally

1. Download and install Node.js from the [official website](https://nodejs.org/en/download)
2. Open the project in Visual Studio Code, JetBrains, or another IDE of your choice
3. Enter the following commands in the terminal:
```
npm install
npm install @reduxjs/toolkit react-redux
npm run dev
```
4. A localhost link will appear in the terminal; click it while holding down the Ctrl key.

## Project principles
The project is built using React and Vite, with TypeScript and JavaScript.
The "stop list" is implemented using Redux Toolkit rather than local `useState` so that the state is accessible across multiple independent components (`MenuList`, `StopList`) without prop drilling.
Search and filtering (by category and case-insensitive) are performed using `filter()` on the raw data during every render—this is the simplest and most predictable approach for this volume of data.

If an invalid return time is entered (e.g., outside allowed limits), the system automatically sets the value to the maximum (23 and 59, respectively). This approach needs to be agreed upon with the client, and alternative solutions should be discussed.

## Features not yet implemented
All functionality specified in the technical requirements has been fully implemented. Potential future improvements are limited to additional features and cosmetic tweaks that do not affect the project's core objectives.
These include:
1. Adding animations for closing the modal window and adding a dish to the stop list
2. Aligning elements vertically within cards and panels
3. Conducting unit testing

etc.