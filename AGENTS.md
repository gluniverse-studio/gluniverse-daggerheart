# GLUniverse Daggerheart

- Search `IMPLEMENTATION.md` by feature for migration rules, data contracts, design decisions and checks. Read the matching section before changing those behaviours.
- Edit `design/` and run the port scripts for generated styles and UI. Keep derived values in DataModels and shared sheet/chat behaviour in documents.
- Edit compendiums in `src/packs-src/`. Build from committed snapshots. Run `npm run typecheck` for system changes and `npm run build:packs` for content.
- Releases are manual. Keep the manifest URL stable and the download URL versioned.
