# killswitch

Access-control configuration for a private desktop application.

This repository contains the public allowlist that the application reads at startup. The application source and deployment configuration are private.

## Files

- `allow.json` - status flag, minimum supported version, operator message, and authorized user hashes.
- `allow.txt` - legacy allowlist placeholder.

## How it works

The desktop client fetches `allow.json` and checks:

1. `status` is `active`.
2. The installed client version is at least `min_version`.
3. The current user has a matching entry in `whitelist`.

If any check fails, the client shows the optional `message` and disables access.

## Notes

- The allowlist is intentionally small and human-readable.
- The application code, signing keys, and deployment configuration are not in this repository.
- Do not submit credentials, tokens, or personal data in issues or pull requests.

## Contact

Dhruv Aswani - [dhruvaswani4@gmail.com](mailto:dhruvaswani4@gmail.com)
