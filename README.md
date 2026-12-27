# DocuMind Reading Room

Private deployment snapshot of the invitation-only document library. The local SQLite database, user documents, environment files and credentials are excluded.

## Source

The source is packaged for browser upload. Extract the two small archives to read or edit the API and React application. The model archive is split into consecutive parts for GitHub. Use Git Bash or Linux from the repository root.

~~~bash
tar -xzf api.tar.gz
tar -xzf ui.tar.gz
cat models.tar.gz.* | tar -xzf -
sha256sum -c MODELS.sha256
~~~

- The API archive contains FastAPI, the retrieval and generation code, and fictional starter files.
- The UI archive contains the Vite project and the original fonts and illustrations.
- The four model parts contain the trained classifiers, clustering and anomaly models, MiniLM and associated assets. Render verifies all 33 checksums at build time.

## Hosting

Render builds Dockerfile.render from the repository root and serves /healthz. Configure DATABASE_URL, DOCUMIND_JWT_SECRET, SIGNUP_CODE and PUBLIC_ORIGIN privately on Render. The origin must be the exact production Vercel origin without a trailing slash. Keep secrets out of Git.

The Vercel project uses this repository root. Its root vercel.json unpacks the frontend and proxies /api to the Render service. Browser Qwen is optional. Users can ask for cited excerpts without downloading the browser model.

This deployment is a demo. Use fictional documents only. Keep the original development project for training and for the local Ollama mode. To publish a new snapshot, update the relevant archive and any changed checksums together.
