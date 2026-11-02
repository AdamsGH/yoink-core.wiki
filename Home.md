# Documentation

Yoink runs a Rust bot and HTTP API with a React Mini App. Native Turso stores application state. The server supervises confined workers for media and content processing.

## Use Yoink

- [Downloads](Downloads): commands, settings, cookies, history, and content rules.
- [Music](Music): provider links, cards, and optional audio.
- [Stats](Stats): group analytics, commands, and access.
- [Insight](Insight): summaries, prompts, and AI configuration.
- [Inbox](Inbox): saved items, classification, and GitHub Stars.

## Operate an instance

- [Installation](Operations-Installation)
- [Configuration](Operations-Configuration)
- [Deployment](Operations-Deployment)
- [Local releases](Operations-Releases)
- [Image publication](Operations-Publication)
- [Backup and restore](Operations-Backup-Restore)
- [Legacy PostgreSQL import](Operations-Import)
- [YouTube services](Operations-Youtube-Services)
- [Optional user-mode Telegram session](Operations-User-Session)

## Understand the system

- [Runtime architecture](Architecture-Overview)
- [Authorization](Architecture-Access-Control)
- [HTTP API](Architecture-Api)
- [Persistence and recovery](Architecture-Persistence)
- [Worker protocol](Architecture-Worker-Protocol)
- [Product lifecycle and configuration](Architecture-Products)
- [Frontend architecture](Architecture-Frontend)
- [Native database decision](Architecture-Decisions-0003-Native-Turso-Runtime)

## Develop and verify

- [Development checks](Development-Verification)
- [Local GitHub CI runner](Development-Local-Ci)
- [Media fixtures](Development-Media-Fixtures)
- [Insight fixtures](Development-Fixtures-Insight)
- [Inbox fixtures](Development-Fixtures-Inbox)
- [Documentation and Wiki export](Development-Documentation)

Commands use the repository root unless a page states another working directory. Standalone server defaults differ from the supplied Compose deployment.
