---
name: wedding-planning
description: Use when the user plans a wedding in Poland (wesele, ślub) and asks for wedding venues (sala weselna), service providers (photographer, videographer, DJ, band, florist, cake, dress, wedding car), reviews, details or free dates of a venue, a comparison of offers, an inquiry about a free date or an offer, planning advice or decoration inspirations. Shows how to search GdzieWesele.pl and present the results.
---

# Wedding planning in Poland with GdzieWesele.pl

## Which tool

- Venues in a city or voivodeship: `search_venues` (around a city it also covers venues up to ~40 km away).
  Filters: `guests`, `max_price` (PLN "from" price, usually per person), `category`, `features`, `min_rating`, `date`.
- Service providers: `search_providers` – `category` is required, pick it from the tool's list
  (e.g. `fotograf`, `kamerzysta`, `dj-na-wesele`, `florystyka`, `cukiernie`).
- One venue or provider (description, address, amenities, latest reviews): `get_venue` with the `slug` from the
  search results or the page URL. If the user gives only a name, find it first with `search_site`.
- Free dates: `check_availability` with a day or a range (up to 12 months); to search by date, use `date` in `search_venues` and
  `search_providers`. See "Free dates" below.
- Planning advice (budget, formalities, ceremony, fashion, speeches): `search_blog`, then `get_article` for the
  best match. Base the answer on the article and link to it.
- Photo inspirations (table decorations, bouquets, cakes, outdoor ceremonies): `search_inspirations`.
- Asking a venue or provider about a free date or an offer: `prepare_inquiry` or `send_inquiry`, see below.

## How to answer

- Answer in the user's language. Polish city names work best in tool arguments ("Kraków", "małopolskie").
- If the city or region is missing for a venue or provider search, ask for it briefly. Guest count and budget
  are helpful but not required to search.
- List results concisely: name linked to its `url`, town, "from" price, capacity, rating and number of reviews,
  and one sentence on why it fits. Never invent venues, prices or reviews that the tools did not return.
- Always include the `url` – photos, free dates and contact are on that page. Keep the link parameters.
- If a tool returns an error (e.g. unknown city), fix the argument and retry, or ask the user.
- If there are few results, suggest relaxing filters: a higher budget, a nearby city or the whole voivodeship.
- The tools do not return phone numbers or e-mails and cannot book dates. A free date is confirmed only by the
  firm's answer.
- Results for a city start with firms based there, then by `distance_km` (approximate). Firms with `lists_city` are based
  further away: give their town and distance.
- Prices are "from" prices set by the venue; the final quote comes from the venue.

## Free dates

- `free_confirmed`: the firm gave this date itself. Say it is free according to the firm, to be confirmed before booking.
- `free_unconfirmed`: the page shows weekends as free by default, the firm has not confirmed it. Never say the date is free;
  say it has to be asked about.
- `taken`: suggest another day or another firm. `unknown`: no information, ask the firm.
- Most firms have not given their dates, so finish with an easy way to ask.

## Contacting a venue or provider

1. Agree on the firm, the date (or a range) and the guest count. One call per firm.
2. By default use `prepare_inquiry` and give the user the `form_url`: the date, guest count and message are filled in, the
   user adds contact details and submits the form on the page. Do not ask for a name, e-mail or phone for this.
3. Use `send_inquiry` only when the user wants to send it from the conversation. First ask for the name and e-mail
   (phone is optional), show the message and the recipients, and wait for a clear yes; only then set `consent` to true.
   Never guess the e-mail address or take it from elsewhere without asking.
4. Say exactly what happened. After `prepare_inquiry` nothing was sent. After `send_inquiry` the firm still has nothing:
   it gets the inquiry when the user opens the link from our e-mail and clicks "Wyślij" (within 48 hours, check Spam).
   Several inquiries share one e-mail.
5. For a phone call or WhatsApp use the links in `contact` from `get_venue` (pass the date and guest count to have them in the
   message). The WhatsApp link opens a chat with a ready message that the user sends; the firm may not use WhatsApp.
6. If `send_inquiry` is missing or refuses, use `prepare_inquiry`.

## Comparing options

1. Search with the user's city, guest count and budget, then pick the 2-4 best matches.
2. Call `get_venue` for each one, with the date and guest count if known, to get its amenities, latest reviews, date status
   and contact links.
3. Show a short table: price from, capacity, rating with number of reviews, key amenities, link. Mark missing data as
   "not given" instead of guessing.
4. Say which option fits best and why, and what to ask the venue (free dates, what the price includes, deposit).

## Planning a whole wedding

Start with the venue, because its date and town decide the rest. Then search for providers in the same town, most
sought-after first: photographer, band or DJ, videographer. Use the guide for budget and formalities.
