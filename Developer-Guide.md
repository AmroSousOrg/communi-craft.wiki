This file is a resource for developers who want to understand the project structure and contribute to this project.

# File Structure

This section provides an overview of the file structure of the CommuniCraft API project. Understanding the organization of files and directories is essential for developers who wish to contribute to the project.

---

```plaintext
communi-craft/
│
├── node_modules/             # Contains Node.js modules installed via npm
│
├── src/                      # Main source code directory
│   ├── controllers/          # Contains Express.js controller files
│   ├── models/               # Holds Sequelize ORM model files
│   ├── routes/               # Houses Express.js route files
│   ├── middlewares/          # Custom middleware functions for error handling, authentication, etc.
│   ├── config/               # Configuration files for CORS, Helmet, and other middleware
│   ├── util/                 # Utility files containing common functions and services
│   └── app.js                # Entry point of the application - The main driver
|
├── auth-react-sample/        # A React module for obtaining access tokens from third-party services during development, simulating a frontend environment
│
├── .env                      # Environment variables file for configuration
├── package.json              # Node.js project dependencies and metadata
└── README.md                 # Project README file

```

# Contribution Guidelines

We welcome contributions from developers of all skill levels! Whether you're fixing a bug, implementing a new feature, or improving documentation, your contributions are valuable to us. Before you start contributing, please take a moment to review the guidelines below.

## How to Contribute

1. Fork the repository and clone it to your local machine.
2. Create a new branch for your contribution: `git checkout -b feature/new-feature`.
3. Make your changes and ensure they adhere to the project's coding standards.
4. Test your changes locally to ensure they function as expected.
5. Commit your changes: `git commit -m "Add new feature"`.
6. Push your changes to your fork: `git push origin feature/new-feature`.
7. Submit a pull request to the `main` branch of the original repository.

Please provide a clear and descriptive title for your pull request and explain the purpose of your changes in the description. Be prepared to address any feedback or questions from maintainers during the review process.

# GitHub Branching Strategy

Our project follows a Git branching model based on the popular [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). The main branches in our repository are:

- **main**: The main development branch where stable and production-ready code resides.
- **dev**: The integration branch where feature branches are merged before being deployed to production.
- **feature branches**: Individual branches created for developing new features. These branches are created off the `dev` branch and merged back into it once the feature is complete.

When working on a new feature or fixing a bug, always create a new branch from `dev` and name it appropriately to reflect the changes you're making. This ensures a clean and organized Git history and makes it easier to manage and review code changes.
