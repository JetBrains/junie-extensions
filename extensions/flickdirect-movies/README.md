# FlickDirect Movies

Research movies and television with FlickDirect's public, read-only MCP service. Get answers grounded in published movie facts and original coverage, with canonical source links.

Browse Flick After Dark double features, archived lineups, staff picks and Cult Vault film guides. Search upcoming and now-playing lists by title and date range. Title searches recognize a missing leading article, and article searches favor exact phrases and check sequel numbers.

## Connection

- Endpoint: https://connect.flickdirect.com/mcp
- Transport: remote HTTP using Streamable HTTP MCP.
- Authentication: none; no FlickDirect account or API key is required.
- Publisher: FlickDirect Inc.
- Setup and coverage: https://flickdirect.com/connect.aspx
- Privacy: https://flickdirect.com/legal/privacy
- Terms: https://flickdirect.com/legal/terms
- Support: connect@flickdirect.com

This extension contains connection metadata and the approved public research skill. The hosted service implementation is proprietary and remains private. This package does not contain or license service source, full editorial content or photographs. No new open-source license is applied.

## Research coverage

Find movie/TV identity and published cast/crew facts; international release dates and ratings for the United States, United Kingdom, Germany, France and Canada where available; published during-or-after-credits notices; news, reviews, interviews, videos, podcasts, trivia and brief supplied quote excerpts.

Canadian release dates cover nationwide releases. Canadian film ratings use British Columbia classifications, not a nationwide rating. Missing facts and credits notices remain unknown. A title-level notice does not establish scene timing/count, scene contents or individual television episodes.

The two tools are `search_flickdirect_content` and `get_flickdirect_movie_details`. Use the installed research skill and the live advertised tool schema. Preserve canonical links and published provider parameters. Do not reproduce full articles, reviews, transcripts or photographs.

## Junie

Add the marketplace containing this extension through Junie's `/extensions` interface, then install `flickdirect-movies` in the desired project or user scope. A custom marketplace connection is separate from acceptance into JetBrains' curated default marketplace. Host application access, licensing, tool selection and result presentation remain controlled by the host.

Starter requests:

- Find the canonical FlickDirect record for The Prestige (2006).
- Find published Jurassic Park interviews and reviews.
- Check available country release dates and ratings for a specific movie.
- Does the published overview report a scene during or after the credits?

The service supports research and source retrieval only; it does not publish, change accounts, process payments or train AI model weights.
