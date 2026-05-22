---
description: Show which raw sources have been ingested vs. unprocessed across all domains, plus untriaged _inbox/. No arguments.
---

The user wants a quick status check of the LLM Wiki ingestion state. Run this bash script from the vault root and then format/contextualize the output.

```bash
cd ~/Documents/AI\ Notes || exit 1

total_ing=0
total_unp=0

for domain in apps money politics stocks; do
  dom_ing=0
  dom_unp=()

  # Subfolder structure is flexible — discover whatever exists under <domain>/raw/.
  # Skip hidden dirs like .state/ (script bookkeeping) and .gitkeep placeholders.
  while IFS= read -r raw; do
    fn=$(basename "$raw")
    sub=$(basename "$(dirname "$raw")")
    if grep -rq "raw/$sub/$fn" "$domain/wiki/sources/" 2>/dev/null; then
      dom_ing=$((dom_ing+1))
    else
      dom_unp+=("$sub/$fn")
    fi
  done < <(find "$domain/raw" -mindepth 2 -maxdepth 2 -type f ! -name '.gitkeep' ! -path '*/.*' 2>/dev/null)

  dom_total=$((dom_ing + ${#dom_unp[@]}))
  echo "## $domain ($dom_ing/$dom_total ingested)"
  if [ $dom_total -eq 0 ]; then
    echo "  (no sources yet)"
  fi
  for u in "${dom_unp[@]}"; do
    echo "  ✗ $u"
  done
  echo ""

  total_ing=$((total_ing + dom_ing))
  total_unp=$((total_unp + ${#dom_unp[@]}))
done

inbox=()
while IFS= read -r f; do
  inbox+=("$(basename "$f")")
done < <(find _inbox -mindepth 1 -maxdepth 1 -type f ! -name '.gitkeep' ! -path '*/.*' 2>/dev/null)

echo "## _inbox/ (${#inbox[@]} untriaged)"
if [ ${#inbox[@]} -eq 0 ]; then
  echo "  (empty)"
fi
for f in "${inbox[@]}"; do
  echo "  - $f"
done
echo ""
echo "**Total:** $total_ing ingested, $total_unp unprocessed, ${#inbox[@]} untriaged"
```

**How the check works.** For each raw source file, grep the corresponding domain's `wiki/sources/` directory for citations referencing that filename. A source is "ingested" iff at least one `wiki/sources/` page cites it. This is more robust than filename matching — wiki page titles are human-chosen and may diverge from the raw filename, but the citation back to raw is the truth.

**Subfolders are discovered dynamically.** The original schema scaffolded `raw/{youtube,articles,pdfs,notes}/` but users may add their own (e.g., a YouTube downloader script that creates `raw/transcripts/` and `raw/comments/` instead). The find walks whatever subfolders exist. Hidden dirs (anything starting with `.`) are excluded so script bookkeeping like `raw/.state/` doesn't appear in the status.

**Pair detection (YouTube convention).** If both `<domain>/raw/transcripts/<base>.md` and `<domain>/raw/comments/<base>.md` exist with matching base names, that's a video pair — one logical source. Don't double-count them when suggesting next actions; mention pair-count where relevant.

**After the script runs, add a short tail noting the next sensible action:**

- If a domain has many ✗'s from a single feed (e.g., ≥5 unprocessed in `apps/raw/transcripts/`), suggest: "Use the `batch-ingest` skill to process these in waves."
- If `_inbox/` is non-empty, suggest: "Triage the inbox — drop each source into the right domain or discuss."
- If everything is ✓ and inbox is empty, suggest: "Vault is clean. Consider `/lint <domain>` for a health check."

Keep the tail short — one or two sentences.
