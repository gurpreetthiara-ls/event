# Repository

Initialized automatically by the agentic dev factory because this repository had no commits yet.

## Setup

```
npm install
```

## Running

```
npm start
```

Starts the server on `PORT` (default `3000`).

## Testing

```
npm test
```

## API

### `GET /health`

Health check endpoint suitable for local and container health checks (e.g. Docker `HEALTHCHECK`, Kubernetes liveness/readiness probes).

- Returns HTTP `200` when the application is running.
- Response body is JSON: `{ "status": "ok" }`.
