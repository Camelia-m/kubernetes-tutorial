# Kubernetes Tutorial

A comprehensive tutorial website for learning Kubernetes, built with [Docusaurus](https://docusaurus.io/), a modern static website generator.

## About

This tutorial covers the fundamentals of Kubernetes, including:

- **Kubernetes Basics**: Introduction to Kubernetes concepts and architecture
- **Pods**: Understanding the smallest deployable units in Kubernetes
- **Deployments**: Managing application deployments and scaling
- **Services**: ClusterIP and LoadBalancer service types
- **Installation**: Setting up Kubernetes environments

## Prerequisites

- Node.js >= 20.0
- npm or yarn package manager

## Installation

Install dependencies:

```bash
yarn install
```

or

```bash
npm install
```

## Local Development

Start the local development server:

```bash
yarn start
```

or

```bash
npm start
```

This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.

The site will be available at `http://localhost:3000`.

## Build

Generate static content for production:

```bash
yarn build
```

or

```bash
npm run build
```

This command generates static content into the `build` directory and can be served using any static contents hosting service.

To preview the production build locally:

```bash
yarn serve
```

or

```bash
npm run serve
```

## Deployment

### Using SSH:

```bash
USE_SSH=true yarn deploy
```

### Not using SSH:

```bash
GIT_USER=<Your GitHub username> yarn deploy
```

If you are using GitHub pages for hosting, this command is a convenient way to build the website and push to the `gh-pages` branch.

## Project Structure

```
kubernetes-tutorial/
├── docs/                    # Documentation files
│   ├── kubernetes-basics/   # Kubernetes tutorial content
│   └── tutorial-extras/     # Additional tutorial resources
├── blog/                    # Blog posts
├── src/                     # Source files (components, CSS, pages)
├── static/                  # Static assets (images, etc.)
└── docusaurus.config.js     # Docusaurus configuration
```

## Contributing

Contributions are welcome! Feel free to submit issues or pull requests to improve the tutorial content.

## License

This project is open source and available for educational purposes.
