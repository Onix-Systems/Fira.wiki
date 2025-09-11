# Fira - Modern Project Management Platform

Professional project management platform with Kanban boards, team collaboration, and flexible deployment options. Built for software development teams who need visual task management and seamless workflow integration.

**Landing Page:** [https://onix-systems-android-tasks.dev.onix.team/landing/index.html](https://onix-systems-android-tasks.dev.onix.team/landing/index.html)

## Overview

Fira is a comprehensive project management solution that combines the simplicity of Kanban boards with powerful team collaboration features. The platform supports both local development and production deployment, making it suitable for teams of all sizes.

## Key Features

### Project Management
- **Visual Kanban Boards** - Organize tasks across workflow columns (Backlog, Progress, Review, Testing, Done)
- **Project Dashboard** - Complete overview with search, filtering, and project creation
- **Task Management** - Full lifecycle management with drag-and-drop, comments, and time tracking
- **Team Collaboration** - Multi-developer workflows with role-based access

### Technical Capabilities
- **Dual Deployment** - Local development and production web application modes
- **File System Integration** - Direct folder access via Browser File System API
- **Git Integration** - Automatic version control for task state changes
- **REST API** - Comprehensive API for programmatic access
- **Authentication** - Secure user management with session handling

## Quick Navigation

- [Installation Guide](installation.md) - Get started with Fira
- [API Documentation](api.md) - Complete API reference
- [Deployment Guide](deployment.md) - Production deployment options
- [Configuration](configuration.md) - System configuration and setup

## Architecture Overview

Fira uses a folder-based task management system where task status is determined by file location:

```
project-name/
├── backlog/              # New tasks awaiting assignment
├── progress/dev-name/    # Tasks in active development
├── review/dev-name/      # Tasks under code review
├── testing/dev-name/     # Tasks in QA/testing phase
└── done/dev-name/        # Completed tasks
```

Tasks are stored as Markdown files with YAML frontmatter containing metadata like estimates, time tracking, and developer assignments.

## System Requirements

- **Browser**: Chrome, Firefox, Safari, Edge (modern versions)
- **Python**: 3.7+ (for server deployment)
- **Storage**: ~10MB disk space
- **Network**: Internet connection for team collaboration features

## Quick Start

Choose your preferred deployment method:

1. **[Local Development](installation.md#local-development)** - Best for testing and single-user scenarios
2. **[Docker Deployment](deployment.md#docker-deployment)** - Containerized deployment with all dependencies
3. **[Kubernetes Deployment](deployment.md#kubernetes-deployment)** - Enterprise-grade scalable deployment

## Support

For questions and support:
- Create an issue in the [GitHub repository](https://github.com/your-org/fira)
- Contact: sales@onix-systems.com
- Documentation: Browse the sections in the navigation menu

## License

This project is licensed under the MIT License.

---

Built with modern web technologies for efficient project management and team collaboration.