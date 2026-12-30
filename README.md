<h1 align="center">
	TypeScript Template
  <br />
  <br />
	<a href="https://notbyai.fyi"><img src="https://raw.githubusercontent.com/Tolga1452/ts-template/main/assets/notbyai.png" height="42px" /></a>
  <br />
  <a href="https://github.com/Tolga1452/ts-template/generate"><img alt="Use this template" src="https://img.shields.io/badge/use_this-template-2ea44f?logo=github" /></a>
  <br />
  <a href="https://github.com/Tolga1452/ts-template/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/Tolga1452/ts-template" /></a>
  <a href="https://github.com/Tolga1452/ts-template/releases"><img alt="Release" src="https://img.shields.io/github/v/release/Tolga1452/ts-template?display_name=tag" /></a>
  <a href="https://www.typescriptlang.org"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" /></a>
  <a href="https://bun.sh"><img alt="Bun" src="https://img.shields.io/badge/Bun-000000?logo=bun&logoColor=white" /></a>
</h1>

This is a simple base template for starting new TypeScript projects.

**Other templates created using this template:**
- [Discord App Template for TypeScript](https://github.com/Tolga1452/ts-discord-app-template)

## Getting started

Install [Bun](https://bun.sh), then install the pinned dependencies:

```bash
bun install --frozen-lockfile
```

Start development with watch mode:

```bash
bun dev
```

Run without watch mode:

```bash
bun start
```

Update dependencies when you intend to refresh the lockfile:

```bash
bun update
```

## Docker

Build and restart the containers:

```bash
bun docker:restart
```

The replacement image is built while the current containers keep running. If the build fails, the running containers are not stopped. A successful build recreates the containers, which may briefly interrupt the service.
