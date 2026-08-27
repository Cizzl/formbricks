# Formbricks 5.4.0 on Coolify

This repository contains the production Docker Compose stack from the Formbricks `5.4.0` release, prepared for deployment as a Coolify Docker Compose resource.

## Coolify

1. Create a new **Docker Compose** resource and connect this repository.
2. Set the domain to your public HTTPS URL, for example `https://forms.example.com`.
3. Add the variables from `.env.example` in Coolify. Generate every secret separately with `openssl rand -hex 32`.
4. Deploy. Coolify should expose only the Formbricks web service on port `3000`.

Keep `HUB_API_URL=http://hub:8080` and the internal `REDIS_URL` unchanged. Do not publish PostgreSQL, Valkey, Hub, or Cube ports.

## Verification

After deployment, check:

```text
https://forms.example.com/health
```

The `formbricks-migrate` and `hub-migrate` jobs should complete successfully. The `formbricks`, `hub`, `cube`, `postgres`, and `redis` services should remain running.

The Compose and Cube files were copied from the official Formbricks `5.4.0` release. Review the upstream release and migration notes before upgrading or migrating an existing v4 installation.
