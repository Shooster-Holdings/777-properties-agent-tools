---
name: find-commercial-space
description: Find and compare current 777 Properties office space, commercial buildings and land in Broward County. Use for listing availability, asking price, size and leasing inquiries.
---

# Find commercial space

Connect to the public Streamable HTTP server at https://777properties.com/mcp without credentials. Call `list_taxonomy` to resolve a city or property type to a supported slug. Call `search_listings` with the user’s city, type, status or keyword. For example, offices for lease have the type `offices-for-lease`.

For a shortlist, pass each selected slug to `get_listing`. Compare location, size, and the asking price with its published unit or billing period. Treat a missing price as “contact for pricing.” Cite each listing’s canonical URL. If no property matches, report which filters you applied. Keep alternatives outside the requested area clearly identified.

Use `get_contact_info` when someone asks about a tour or wants to confirm current availability. Send them to the listing’s published application URL or the leasing team as appropriate. The public tools provide information and cannot book a tour.

For an HTTP-only client, use https://777properties.com/api/taxonomy and https://777properties.com/api/properties. The published request formats are at https://777properties.com/openapi.json.
