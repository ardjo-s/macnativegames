# MacNativeGames

## Conventions

- Keep source, required dependencies, tools, tests and documentation in the project. Store generated apps, full build copies, extracted data, caches and test archives outside it. Keep links to these large directories outside the source tree as well.
- Use an external `TOTK_build` directory or pass an external path with `--work`. Store test runs in a separate `tests` directory under the user data directory.
- Document how to verify changes and where to find external evidence. Preserve user data and build artifacts, and obtain approval before deleting them.
