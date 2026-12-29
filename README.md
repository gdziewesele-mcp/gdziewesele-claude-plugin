# GdzieWesele.pl – plan a wedding in Poland

[GdzieWesele.pl](https://www.gdziewesele.pl/) is a nationwide Polish directory of wedding venues and wedding service
providers. This plugin connects Claude to the directory and teaches it how to search, compare and present the results,
so couples can plan a wedding in plain language, in Polish or English.

## What you can do

- **Find venues** in any Polish city or voivodeship by guest count, price, type, amenities and rating. A city search
  also covers venues up to about 40 km away.
- **Find service providers**: photographers, videographers, DJs, bands, florists, cakes, dresses, wedding cars and more.
- **Check one venue or company**: description, address, capacity, starting price, amenities and latest reviews.
- **Check free dates**: a day or a range. Dates given by the company are told apart from dates that still need to be
  confirmed with it.
- **Get planning advice** from the GdzieWesele.pl guide: budget, formalities, ceremony, fashion and speeches.
- **Browse photo inspirations**: table decorations, bouquets, cakes and outdoor ceremonies.
- **Contact a venue or company**: get links to its phone, WhatsApp and inquiry form, with the date and guest count filled in, or
  let Claude send the inquiry. The company receives it only after you confirm it with a link we e-mail to you.

Every result links to its page on GdzieWesele.pl, with photos and a contact form.

## Install in Claude Code

```
/plugin install gdziewesele --marketplace gdziewesele-mcp/gdziewesele-claude-plugin
```

## Example prompts

- Find a wedding venue near Toruń for 100 guests with accommodation, up to 300 PLN per person.
- Polećcie fotografa ślubnego w Krakowie z oceną co najmniej 4,5.
- Compare three restaurants in Kielce that can host 80 guests.
- Czy Zajazd Polesie ma wolny termin 10 czerwca 2028?
- Jak zaplanować budżet wesela na 120 osób?
- Zapytaj trzy najlepsze sale pod Krakowem o wolny termin w czerwcu 2028 na 120 osób.

## What is inside

- One skill, `wedding-planning`, with instructions for choosing the search tools and presenting results.
- One remote MCP server, `https://www.gdziewesele.pl/mcp`. It needs no account or API key.
  All tools are read-only except `send_inquiry`.

The plugin runs no code on your computer: it has no hooks, scripts or packages to install.

## Privacy

The server receives only the parameters that Claude sends to its tools, not your conversation. It returns public directory
data. If you ask Claude to send an inquiry, the server also receives your name, e-mail address, message and, if you give
it, phone number. They go to the chosen company only after you confirm by e-mail; unconfirmed data is deleted within three
days. Search requests are logged for usage statistics. Details:
[privacy of the MCP server](https://www.gdziewesele.pl/asystent-ai#prywatnosc).

Results are ordered by distance and rating, without paid promotion. Prices are starting prices given by the companies, so confirm the final
quote with them.

## Support

Write to info@gdziewesele.pl or use the [contact form](https://www.gdziewesele.pl/informacje/kontakt).
