---
name: soul-studio
description: Visual customization and growth tracking tool for OpenClaw AI agents. Manage agent personalities, track development, and analyze agent behavior.
---

# Soul Studio

A visual customization and growth tracking tool for OpenClaw AI agents.

## Features

- **Visual Personality Editor**: Intuitive UI for customizing agent identity (SOUL.md, IDENTITY.md, etc.)
- **Growth Tracking**: Monitor agent development progress over time
- **Behavior Analytics**: Analyze agent patterns and interactions
- **Memory Visualization**: Visualize agent memory structure
- **Theme Management**: Apply visual themes to agent interfaces
- **Configuration Sync**: Sync agent config files with web UI

## Usage

Soul Studio provides a web interface for managing OpenClaw agents.

### Web UI

```bash
# Start the web interface
cd /path/to/soul-studio
npm start

# Access at http://localhost:3000
```

### Configuration

Soul Studio reads and writes to standard OpenClaw workspace files:

- `SOUL.md` - Agent identity and personality
- `IDENTITY.md` - Basic agent information
- `USER.md` - User information
- `MEMORY.md` - Long-term memory
- `memory/YYYY-MM-DD.md` - Daily logs

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/AICreator-Wind/soul-studio.git
   cd soul-studio
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the server:**
   ```bash
   npm start
   ```

4. **Open in browser:**
   ```
   http://localhost:3000
   ```

## Tech Stack

- **Frontend**: Next.js 16, React 19, TypeScript
- **Styling**: Tailwind CSS 4, shadcn/ui
- **Database**: PostgreSQL
- **Backend**: Node.js 22, Express

## Links

- **GitHub Repository**: https://github.com/AICreator-Wind/soul-studio
- **Documentation**: https://github.com/AICreator-Wind/soul-studio/blob/main/README.md
- **Issues**: https://github.com/AICreator-Wind/soul-studio/issues

## License

MIT License

## Author

- **GitHub**: [AICreator-Wind](https://github.com/AICreator-Wind)

## Notes

Soul Studio is designed to make OpenClaw agent customization accessible to users who aren't comfortable editing markdown files directly. It provides a visual interface for managing agent personality, tracking growth, and analyzing agent behavior patterns.

---

**Soul Studio** - Making OpenClaw customization simple! 🐈