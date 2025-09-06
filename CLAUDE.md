# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Ansible role for setting up Consul as a client agent on systems with Homebrew. The role uses HashiCorp's Homebrew tap to install Consul binaries, creates configuration files, and enables the service.

**Current Status**: Role structure implemented with full Ansible role components including tasks, handlers, templates, defaults, and meta files.

## Ansible Role Structure

When implementing this role, follow standard Ansible role directory structure:

```
├── tasks/          # Main tasks for the role
├── handlers/       # Handlers for service management
├── templates/      # Jinja2 templates for config files
├── vars/           # Variables for the role
├── defaults/       # Default variables
├── files/          # Static files to copy
└── meta/           # Role metadata and dependencies
```

## Key Implementation Details

- Target platforms: Systems with Homebrew (macOS, Linux on x86_64 and ARM64)
- Installation method: HashiCorp's Homebrew tap
- Service management: Enable Consul as a system service via brew services
- Configuration: Generate Consul client configuration files using HCL format
- Configuration location: Uses Homebrew prefix (e.g., /opt/homebrew/etc/consul)

## Development Workflow

Since this is an Ansible role:
- Test with `ansible-playbook --check` for dry runs  
- Use `ansible-lint` to validate role syntax (if available)
- Test on systems with Homebrew (macOS, Linux) or use Molecule for testing (if configured)
- Verify Homebrew prefix detection works correctly across different platforms

## Documentation Maintenance

**IMPORTANT**: When making changes to variables, defaults, configuration options, or any role behavior:
- Always update the README.md file to reflect the latest state
- Ensure all variable names, default values, and configuration examples in README.md match the actual implementation
- Update usage examples if new variables are added or existing ones are modified
- Keep the README.md synchronized with defaults/main.yml and any template changes

## Role Purpose

Personal use role for systems with Homebrew, designed to be forkable for others' use. Supports both macOS and Linux systems where Homebrew is available.