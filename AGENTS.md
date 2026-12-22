# Bluebell contributor guidance

This repository owns the public project description, website and design proposals. Keep reusable Kotlin Multiplatform patterns separate from application-specific gameplay, providers and privacy decisions.

- Check links and paths against a clean checkout. Review the rendered website at narrow and wide widths when changing HTML.
- Describe proposals as proposals. Only document installation, target support or release commands when a consumer can verify them from approved public material.
- Preserve licensing, notices and provenance. Keep nonpublic source, internal operations and credentials out of public changes.
- Use concise, imperative commit subjects and prefer Conventional Commits. Keep changes focused. In the pull request, summarize the change, link related issues, list checks and results, and include screenshots for visible website changes.

The Pages workflow deploys `docs/` on pushes to `main`. Treat integration as a deployment decision. No SDK build is available in this checkout.
