---
name: research-property-articles
description: Find and cite 777 Properties articles on commercial leasing and ownership. Use when a reader asks for the company's published guidance or a source for a leasing question.
---

# Research property articles

Connect to https://777properties.com/mcp using Streamable HTTP. Use `list_categories` to find the relevant category slug, then `list_articles` with that category or a short keyword. Use `get_article` with a matching article slug to read the complete published text.

Answer using the article body, cite its canonical page at https://777properties.com followed by a slash and the article slug, and mention publication date when timing affects the answer. A market observation in an article may predate today’s inventory. Retrieve current rent or availability from the listing tools if the user asks for it.

If no article supports the question, say so. For questions about a specific lease or listing, `get_contact_info` provides the company’s public contact page. HTTP clients can also search https://777properties.com/api/articles?q=leasing.
