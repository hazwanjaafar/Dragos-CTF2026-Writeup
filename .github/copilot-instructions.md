# Copilot Instructions

## Repository Overview

This is a content-focused repository rather than a software application. Its current material consists of Markdown documentation and supporting challenge evidence such as PCAP captures, logs, images, archives, and binaries. There is no configured application language or package manager.

## Folder Structure

Materials are grouped by category, with individual topic or challenge folders beneath them. For example, `Collection/` contains challenge writeups and related assets, while `Project Blackout/` contains topic-specific evidence. Other top-level categories follow the same general organization.

When adding documentation, keep it with the relevant category or topic and link supporting files using relative paths. Avoid modifying or removing existing evidence unless the task specifically requests it.

## Build and Test

No build, test, or lint commands are configured. For documentation-only changes, run:

```sh
git diff --check
```

If executable code or a package manifest is introduced later, document and use the project's established build and test commands.

## Configuration and Secrets

There is currently no package manifest or `.env` template. Do not commit credentials, API keys, or machine-specific secrets. Treat addresses and URLs embedded in challenge evidence as historical data; review newly added configuration for project-specific values before committing.
