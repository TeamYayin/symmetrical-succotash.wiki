# Getting Started

This guide explains how to set up and run the Yayin AI Lab website on your local development machine.

## Prerequisites

Ensure you have the following installed on your machine:
* **Node.js** (v18 or newer recommended)
* **npm** (comes with Node.js)
* **Git**

## Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd new-yayin-website
   ```

2. **Install dependencies:**
   The project uses `npm` as its package manager. Run the following command in the project root:
   ```bash
   npm install
   ```

3. **Run the development server:**
   Start the Next.js development server by running:
   ```bash
   npm run dev
   ```

4. **View the site:**
   Open your browser and navigate to [http://localhost:3000](http://localhost:3000). The page will auto-reload automatically whenever you make edits to the code or content.

## Production Build

To create an optimized production build of the website:
```bash
npm run build
```

To test the production build locally:
```bash
npm run start
```
