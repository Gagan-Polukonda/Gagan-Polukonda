# Gagan Polukonda

Backend engineer. Fremont, CA.

## How I work

I design the contract before I write code — entities and relationships first,
then the API shape, then the service layer. If I can't say what goes in and
what comes out, I'm not ready to build it.

I break work into steps small enough to verify one at a time, and check each
one before starting the next.

I keep reusable pieces separate from the applications that consume them. A job
queue is a library. The service using it is a different repo.

I'd rather break something on purpose than assume it holds. Killing a worker
mid-job taught me more about delivery guarantees than reading about them did.

My READMEs say what isn't built yet. A known gap is cheaper than a surprise.

## What I'm building

**[colony](https://github.com/Gagan-Polukonda/colony)** — FastAPI job service.
Idempotent workers, API-key auth, ownership-based authorization, Docker Compose
stack.

**reliable-redis** *(private)* — the Redis job-queue library colony runs on.
At-least-once delivery with idempotency keys for exactly-once effect.

## Day job

Founding developer at a pre-seed healthcare startup — backend, data, and the
AWS the platform runs on.

[LinkedIn](https://www.linkedin.com/in/gagan-polukonda/) · [Portfolio](https://gagan-website.gaganpolukonda.workers.dev/)
