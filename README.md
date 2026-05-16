# Learning Is Continuous

## Setup

This project is a Hugo site with a JavaScript toolchain. Follow the steps below to install dependencies and run the site locally.

### Prerequisites

- `nvm` for Node.js and npm version management
- `hugo` installed globally

### Install Node.js and npm using nvm

Install NVM:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```
Then restart your shell.


Install the latest stable Node.js and npm:

```bash
nvm install --lts
```

### Install Hugo

On Linux, one option is:

```bash
sudo snap install hugo
```

You can also install Hugo using your preferred package manager or follow the official Hugo installation guide.

### Run the project locally

Official steps are available at: https://getdoks.org/docs/start-here/installation/

From the project directory:

```bash
npm install
```

If npm reports audit issues, you can try:

```bash
npm audit fix
```

Start the local development server:

```bash
npm run dev
```
Open the local site in your browser when the server is ready.
