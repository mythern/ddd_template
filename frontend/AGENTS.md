<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. If dependencies are installed and `node_modules/next/dist/docs/` exists, read the relevant guide there before writing code. Otherwise rely on project files, `package.json`, and version-specific constraints. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## Verification

Use non-mutating commands for frontend validation.

```bash
npm run lint
```

## Artifact-Generating Checks

These commands create generated artifacts and should be run only when those
artifacts are intended.

```bash
npm run build
```
