# Swipe-file data collection — agent instructions

Goal: for each assigned brand, pull its **top 5 Facebook ads by impressions** from Parker and save one JSON file per brand.

## Tools
Load via ToolSearch: `select:mcp__09d7e53a-3c2d-42a0-861d-46ea13d61bfb__search_competitor_facebook_ads`

## Steps per batch
1. **Resolve all assigned brand names in ONE call**: mode=`search_brand_by_name`, `brandNames`=[all names in your batch], `brandId`=`b08af5da-919f-4ee4-a420-1aaa40b49bd4` (always pass this brandId on every call — it's the client auth).
2. Pick the right match per brand: `exact` matches are safe. For `prefix`/`partial`, check `about`/`category` plausibly matches the brand (well-known US DTC brand). Prefer BLUE_VERIFIED / higher totalAdsScraped when ambiguous. If no plausible match or totalAdsScraped is 0/null → record as missing.
3. For each resolved brand: mode=`discover`, `externalBrandId`=<id>, `sortBy`=`impressions_rank`, `sortOrder`=`asc`, `limit`=5, `sampleAdsPerBrand`=5, `hasAnalysisOnly`=false.
4. Write ONE file per brand: `data/<NN>-<slug>.json` (NN = the brand's position number you were given, zero-padded to 3; slug = lowercase name, non-alphanumeric → `-`).

## JSON schema per brand file
{
  "name": "<display name as given to you>",
  "category": "<facebookPageCategory or ''>",
  "logo": "<logoUrl or ''>",
  "ads": [
    {
      "rank": <1-5, sequential by returned order (NOT currentRank — it can repeat)>,
      "type": "video" | "image",            // from adType: "video"→"video", "static"→"image"
      "title": "<adTitle, else headline, else first ~60 chars of adContent>",
      "launch": "<launchDate>",
      "days": <daysRunning>,
      "trend": "<trendSummary or 'n/a'>",
      "hook": "<textHook or verbalHook or visualHook or headline — the most compelling one, quote it; if video has verbal+visual pick verbal>",
      "angle": "<angle field, else ''>",
      "copy": "<adContent trimmed to ~200 chars, single line>",
      "media": "<videoUrl for video ads, imageUrl for static ads — MUST be an auth.heyparker.ai storage URL; if only expiring scontent-*.fbcdn.net URLs exist, use thumbnailUrl but append field \"mediaUnstable\": true>"
    }
  ]
}

## Rules
- NEVER use ad-account data — only this public Parker ad-library data.
- Fewer than 5 ads returned → save what exists.
- Brand unresolvable → add to a single `data/missing-<batchNN>.json`: {"missing": [{"name": "...", "reason": "..."}]}.
- Escape nothing — write raw JSON (the build script handles HTML escaping).
- Final message: report ONLY a compact summary line per brand: name → ok(5)/ok(n)/missing.
