# Accuracy and limits

What could make the map better, and its known limitations. Back to the [README](../README.md).

The accuracy sections are in the [README](../README.md#accuracy).

## What AI Could Help With

| Problem | Approach |
|---------|----------|
| ~56 unmatched wards | An LLM trained on Kannada place names; the hand-built name map is a useful starting point |
| Outdated ward polygons | AI document processing on BBMP's scanned PDF ward maps, aligned to satellite imagery |
| No complaint locations | Geocoding trained on Bangalore address patterns: informal locality names, Kannada spellings, survey plot numbers |
| No pothole locations | Dashcam footage with GPS timestamp matching (iWatchRoad method, arXiv 2025) |
| Fake resolutions | Flag wards where the "resolved" rate spikes without a matching drop in new complaints |
| Informal settlement edges | Satellite imagery models; 95-99% accuracy shown for Maharashtra slum boundaries |

## Known Limitations

| Limitation | Detail |
|-----------|--------|
| Obsolete GeoJSON | 243-ward draft; legal count is 225 since Sep 2023 |
| ~56 grey wards | Have complaints; naming mismatch prevents them from showing |
| 198-ward Sahaaya names | CKAN names may not map to current 225-ward structure |
| Data ends Jun 2025 | All time windows anchored to June 19 |
| No complaint coordinates | Pulse markers sit at ward centroids only |
| Pothole data has no timestamps | Same count applied to all time windows |
| "Closed" does not mean resolved | Bulk closures are not detectable |
| No test suite | TypeScript is the primary correctness check |
