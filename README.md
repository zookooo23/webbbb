# f6ok portfolio
Upload the contents (including hidden .github folder) to your public GitHub repository, branch main. In Settings > Pages choose GitHub Actions as the source. Run Publish portfolio from Actions if needed.
Add any PNG, JPG, WEBP, GIF or AVIF to assets/ and commit to main. The workflow regenerates gallery.json and deploys the website automatically. Use descriptive filenames for captions. No HTML editing required. For local previews, run python -m http.server and open localhost:8000. The included gallery.json is a snapshot; the workflow refreshes it on GitHub.
The interactive menu is a browser simulation, not a Roblox script. The Discord chat is a labeled example. Video availability depends on YouTube embedding permissions.

## Open source
Upload public scripts to opensource/ (Lua, Luau, TXT, Python, JS or JSON). The workflow generates scripts.json on every deployment. Visitors can preview, copy or download them. Do not upload private scripts or credentials. Add a license to scripts you intend to release. For local testing, scripts.json must be regenerated manually using the workflow Python code.
