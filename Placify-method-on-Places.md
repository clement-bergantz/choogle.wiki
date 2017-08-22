Places have some basic info (name, address, and coordinates).

But it also has super powers.

Call the .placify method on it to fetch data related to rating, reviews, phone number... and a lot more.
Ex : I'm looking for the rating of l'Evidence Café (located in an 'evidence' variable).
$ evidence.placify.rating => 4,7

The placify method is an instance method that looks for the Google Place equivalent of the place (via it's api_goolge_id).

This will be super useful when displaying cards on the map (and of course for the final result).

I tried to comment my code, because it's not that straightforward. Do not hesitate to ask me about it.

Useful links:
- Find full data options here: https://developers.google.com/places/web-service/details
- Gem doc: https://github.com/qpowell/google_places