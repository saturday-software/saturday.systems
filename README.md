# saturday.systems

## Commands

All commands are run from the root of the project. This project uses [mise](https://mise.jdx.dev/) for task running and tool management. Run `mise install` to set up the required tools.

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `mise install`            | Installs tools and dependencies                  |
| `mise run dev`            | Starts local dev server at `localhost:4321`      |
| `mise run build`          | Build your production site to `./dist/`          |
| `mise run preview`        | Preview your build locally via wrangler          |
| `mise run deploy`         | Deploy to Cloudflare Workers                     |
| `bun astro ...`           | Run CLI commands like `astro add`, `astro check` |
