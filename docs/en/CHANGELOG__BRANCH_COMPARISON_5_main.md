# Breaking changes: 5 -> main

Compared: `5` (b728d1a) -> `main` (98b1ce8), generated 2026-12-07.

## Summary

Switching to `main` raises the requirements to PHP 8.4 and Silverstripe framework 6.3.10+ (with Lumberjack 4). Sites on Silverstripe 4 or 5 can no longer install this module.

## Breaking changes

### Composer

- New minimum PHP version: `php` `^8.4` is now required (it was not declared before). Upgrade PHP before switching.
- `silverstripe/framework` changed from `^4.0 || ^5.0` to `^6.3.10`. Silverstripe 4 and 5 projects cannot install `main`. Upgrade the project to Silverstripe 6 first, or stay on branch `5`.
- `silverstripe/lumberjack` changed from `*` to `^4.0`. Projects pinned to an older Lumberjack major version will conflict. Upgrade Lumberjack to 4.x.
