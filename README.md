# FluxGet Desktop Manager

# Complete FluxGet Desktop Properly — Use This Exact Project

I have uploaded the latest FluxGet project ZIP. Continue working inside this project. Do not create a separate project.

The previous attempt added some Tauri 2 files, but the work was incomplete. I need you to finish the application properly.

## Current state of this ZIP

The project contains:
- A React + Vite + TanStack Start starter.
- Partial Tauri 2 configuration in `src-tauri/`.
- `vite.tauri.config.ts`.
- Tauri dependencies and basic package scripts.
- An SVG icon source.

However, the actual FluxGet interface and download service are missing from this ZIP. Do not falsely claim that they are already present.

## Task 1 — Build the actual FluxGet application

Create a complete, polished FluxGet download manager interface in this project.

FluxGet is a Windows desktop download manager with the tagline:

"Download faster. Stay in control."

Build a professional desktop UI with:
- Main Downloads screen.
- Add Download dialog for direct file URLs.
- Download list with filename, status, progress, file size, speed and remaining time.
- Pause, resume, cancel and remove actions.
- Completed downloads section.
- Download settings and save-location settings.
- A clear empty state when no downloads exist.
- A proper application sidebar and navigation.

Use a clean, professional desktop design. Avoid generic AI-looking dashboards, excessive cards, unnecessary gradients and fake statistics.

Do not seed fake downloads or pretend sample items are real.

## Task 2 — Implement real download functionality

Implement a real direct HTTP/HTTPS file download flow.

The user should be able to:
1. Paste a direct file URL.
2. Choose or confirm a filename.
3. Start the download.
4. See actual progress and downloaded bytes.
5. Pause/resume when supported.
6. Cancel the download.
7. See the completed file in the download list.

Do not treat ordinary webpages, YouTube, TikTok or Instagram links as direct file downloads.

Do not bypass DRM, login restrictions or platform protections.

If browser fetch/CORS limitations prevent reliable downloads, implement the appropriate Tauri-native download functionality using Rust and Tauri APIs/plugins, rather than displaying fake progress.

Do not claim native downloading, pause/resume or file saving works unless the implementation actually supports it.

## Task 3 — Finish Tauri 2 integration

Inspect and fix the existing Tauri configuration instead of blindly adding duplicate files.

Complete:
- Rust application entry points.
- `tauri.conf.json`.
- Required Tauri capabilities and permissions.
- Correct frontend build configuration.
- Correct `frontendDist`.
- Correct Tauri development URL and port.
- Required PNG and ICO app icons.
- FluxGet app name and identifier.
- Windows NSIS installer target.
- Correct package scripts.

The current configuration references PNG and ICO icons, but only an SVG icon source appears to have been added. Generate the required icon files from the existing SVG, or create a suitable FluxGet icon and generate all required formats.

## Task 4 — Correct build scripts

Configure the project so these commands work on Windows:

`bun install`

`bun run tauri dev`

`bun run tauri build`

Make sure the scripts exist and match the actual Tauri configuration.

The production build must generate a Windows NSIS setup installer.

Expected installer location:

`src-tauri/target/release/bundle/nsis/`

Do not hardcode a filename if the actual version or architecture changes it.

## Task 5 — Preserve the web project

Keep the normal web preview/build configuration separate from the Tauri desktop configuration where possible.

Do not break the existing web development workflow unnecessarily.

Inspect the TanStack Start SSR/SPА configuration carefully. Make sure the desktop frontend output is actually compatible with Tauri's local frontend loading.

## Task 6 — Test and report honestly

Run the available checks:
- Dependency installation.
- TypeScript/build checks.
- Tests.
- Tauri development/build checks if the environment supports them.

Fix errors that you can reproduce.

Do not say "completed" merely because configuration files were created.

If you cannot build the Windows installer in your cloud environment, finish all source/configuration work and clearly state that I must build it locally.

## Final response

Tell me:
1. What actual FluxGet screens and functionality you implemented.
2. Which files you changed.
3. Whether real direct-file downloading is implemented and tested.
4. Whether Tauri integration is complete.
5. Whether the Windows setup installer was actually built.
6. Exact local commands and expected installer output.

Make the changes directly in the uploaded project. Do not respond with a plan only.

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/4fa3b822-7631-42f1-9f4e-fca460bb557b).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
