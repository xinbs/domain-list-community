## Shadowrocket proxy list

When adding domains to `shadowrocket/proxy.list`:

1. Update the local branch from its GitHub upstream before editing. Preserve unrelated local changes.
2. Add the domains and update both tracked GFWList configurations and their SHA-256 checksums in `shadowrocket/resultant/`.
3. Verify the rules and checksums, commit only the relevant changes, push to GitHub, and confirm the remote branch contains the commit.
