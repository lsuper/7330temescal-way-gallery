# 733 Temescal Way Zillow media grab

Source listing:
- https://www.zillow.com/homedetails/733-Temescal-Way-Redwood-City-CA-94062/15589777_zpid/

Saved contents:
- `photos/` — 145 listing photos
- `floorplan/floorplan_preview.png` — floor plan preview image extracted from the listing page
- `3d_tour/tour_poster.jpg` — 3D tour poster image
- `3d_tour/panos_4k/` — 29 panorama images extracted from the Zillow 3D tour data
- `3d_tour/thumbnails/` — 29 corresponding panorama thumbnails
- `listing_media.json` — listing media metadata from Zillow page state
- `tour_media.json` — 3D tour metadata, including pano URLs and room titles
- `tour_page_capture.json` — raw capture from the 3D tour page
- `download_manifest.json` — file manifest and source URLs for downloaded assets

Useful viewer links:
- 3D tour viewer: https://www.zillow.com/view-3d-home/3ea48438-75c5-4450-b4ca-359911a1c5f8
- Floor plan viewer: https://www.zillow.com/view-floor-plan/b4bffadc-9995-4f58-a5f5-f02cc199499c

Notes:
- The floor-plan viewer page itself returned a Zillow 404 shell in browser automation, so I saved the floor plan preview image plus the viewer URL/metadata.
- The 3D tour was saved in a practical form by downloading its pano metadata and 4K panorama JPGs rather than trying to package Zillow’s interactive viewer itself.
