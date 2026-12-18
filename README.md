# Django Portfolio

## Project retrospective

**Problem.** A static portfolio makes content management cumbersome.

**Engineering decision & trade-off.** Model posts, profiles, tags and comments in Django with generated slugs.

**What changed / evidence.** Source supports content and contact-message models; no traffic outcome. See [project source](djangoPortfolio/base/models.py).

**What I would do differently today.** Enforce slug uniqueness at database level, test permissions and uploads, isolate configuration.

