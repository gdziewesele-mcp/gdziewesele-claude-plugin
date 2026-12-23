---
name: wedding-planning
description: Use when the user plans a wedding in Poland (wesele, ślub) and asks for wedding venues (sala weselna), service providers (photographer, videographer, DJ, band, florist, cake, dress, wedding car), reviews or details of a venue, a comparison of offers, planning advice or decoration inspirations. Shows how to search GdzieWesele.pl and present the results.
---

# Wedding planning in Poland with GdzieWesele.pl

## Which tool

- Venues in a city or voivodeship: `search_venues` (around a city it also covers venues up to ~40 km away).
  Filters: `guests`, `max_price` (PLN "from" price, usually per person), `category`, `features`, `min_rating`.
- Service providers: `search_providers` – `category` is required, pick it from the tool's list
  (e.g. `fotograf`, `kamerzysta`, `dj-na-wesele`, `florystyka`, `cukiernie`).
- One venue or provider (description, address, amenities, latest reviews): `get_venue` with the `slug` from the
  search results or the page URL. If the user gives only a name, find it first with `search_site`.
- Planning advice (budget, formalities, ceremony, fashion, speeches): `search_blog`, then `get_article` for the
  best match. Base the answer on the article and link to it.
- Photo inspirations (table decorations, bouquets, cakes, outdoor ceremonies): `search_inspirations`.

## How to answer

- Answer in the user's language. Polish city names work best in tool arguments ("Kraków", "małopolskie").
- If the city or region is missing for a venue or provider search, ask for it briefly. Guest count and budget
  are helpful but not required to search.
- List results concisely: name linked to its `url`, town, "from" price, capacity, rating and number of reviews,
  and one sentence on why it fits. Never invent venues, prices or reviews that the tools did not return.
- Always include the `url` – photos, free dates and contact are on that page. Keep the link parameters.
- If a tool returns an error (e.g. unknown city), fix the argument and retry, or ask the user.
- If there are few results, suggest relaxing filters: a higher budget, a nearby city or the whole voivodeship.
- The tools do not return phone numbers or e-mails and cannot book dates or send inquiries – point the user to
  the "Wyślij zapytanie" form on the venue page.
- Prices are "from" prices set by the venue; the final quote comes from the venue.

## Comparing options

1. Search with the user's city, guest count and budget, then pick the 2-4 best matches.
2. Call `get_venue` for each one to get its amenities and latest reviews.
3. Show a short table: price from, capacity, rating with number of reviews, key amenities, link. Mark missing data as
   "not given" instead of guessing.
4. Say which option fits best and why, and what to ask the venue (free dates, what the price includes, deposit).

## Planning a whole wedding

Start with the venue, because its date and town decide the rest. Then search for providers in the same town, most
sought-after first: photographer, band or DJ, videographer. Use the guide for budget and formalities.
