---
name: print-price
description: Price printing from VISKO, an Australian print shop, and suggest a VISKO product, size and material for what the customer is printing. Use it when they want a VISKO price, want to compare VISKO's sizes or quantities, or ask which VISKO material suits their print. No print file needed.
---

# Pricing prints with VISKO

VISKO prints business cards, flyers, stickers, adhesive vinyl, banners, signs and posters, delivered within Australia.

1. Call `list_products` and suggest a product, size, material, print option and finishings from what it lists, for what the customer says the print is for.
   When more than one fits, say what sets them apart, using what the catalogue says, and let the customer choose.
   Describe each material only in the catalogue's words: it gives no months or years for how long a material lasts. Offer only the sizes, quantities and finishings it lists.
   Banners come without hems or eyelets.
   Some products come in listed quantities only.
2. Call `get_quote` for each option and show its `display` string as given: it leads with the GST-inclusive total.
   Quote an ex-GST amount only alongside that total.
   If the customer gives a delivery postcode, pass it: VISKO delivers only within its delivery area (street addresses across Australia, not PO Boxes), and when it can't deliver there, tell them before they make or upload artwork.
3. A price from `get_quote` is indicative: it isn't saved and isn't a quote.
   When the customer wants to order, follow the send-to-print skill: take the print file, check it and create a quote they pay on visko.com.au.

If they ask about discounts, any offer is shown on the quote page. Never state or invent a code.
