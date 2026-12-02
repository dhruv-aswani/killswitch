# killswitch

Access-control configuration for a private application.

This repository contains the public allowlist that the application reads at startup. The application source and deployment configuration are private.

## Files

- `allow.json` - status flag, minimum supported version, operator message, and authorized user hashes.
- `allow.txt` - legacy allowlist placeholder.

## Fields

- `status` - whether the allowlist is active.
- `min_version` - minimum supported client version.
- `message` - optional message shown by the client.
- `whitelist` - map of user identifiers to SHA-256 hashes.

## Notes

- The allowlist is intentionally small and human-readable.
- The application code, signing keys, and deployment configuration are not in this repository.
- Do not submit credentials, tokens, or personal data in issues or pull requests.

## Contact

Dhruv Aswani - [dhruvaswani4@gmail.com](mailto:dhruvaswani4@gmail.com)
