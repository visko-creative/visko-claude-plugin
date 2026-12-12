# VISKO for Claude

Print banners, signs, posters, flyers, business cards, stickers and adhesive vinyl in Australia from Claude. Ask for a price, upload your print file to have it checked, and get a quote you pay on [visko.com.au](https://visko.com.au). A person checks every file and sends you a proof; nothing prints until you confirm it.

## What's in it

- **VISKO's connector** at `https://visko.com.au/mcp/claude` (no sign-in): the catalogue, prices, the upload box and file checks, quotes and order status.
- **Two skills** that walk Claude through it:
  - `send-to-print`: from what you want printed to a quote you pay on visko.com.au.
  - `print-price`: prices and the right product, size and material, no file needed.

## How to use it

On claude.ai and in Cowork, add the plugin, then connect VISKO from the plugin's Connectors tab. In Claude Code, install it with these two commands. VISKO connects once it's installed:

```
claude plugin marketplace add visko-creative/visko-claude-plugin
claude plugin install visko@visko
```

Then ask, for example:

- "How much is one 760 × 1220 mm blockout PVC banner, delivered to Melbourne 3000?"
- "What do 1,000 double-sided A5 flyers cost?"
- "Check my print file for an A1 corflute sign before I order."

Files you attach in the chat don't reach VISKO. Upload yours in the box VISKO shows in the chat, or on the upload page it links to; Claude Code gives you the link. You pay and confirm the proof yourself on visko.com.au. If VISKO's review of your paid order asks for changes, you upload the corrected file there too. More: [visko.com.au/connect/claude](https://visko.com.au/connect/claude).

## What it sends

The plugin runs nothing on your computer. Claude sends VISKO's tools what you're printing (product, size, material, print option, finishings, quantity), the delivery postcode if you give one (VISKO keeps only its state or territory), order numbers you ask about, and the IDs VISKO gave your upload and file. VISKO uses the network address each call comes from to tell which calls come from Claude, and to limit how many uploads, file checks, quotes and order lookups come from one network.

Your print file doesn't pass through Claude: the upload box or upload page sends it straight to VISKO's file storage (Vercel Blob, Sydney). When you upload, VISKO sees your own network address and uses it to limit uploads and reviews. Claude sees the check results, which can quote text from your file, such as a font name or a line of text that's too small. After a preflight review, it also gets links to marked-up previews of each page, which work for an hour.

VISKO's tools never ask for your name, email or address; you enter your delivery address when you pay on visko.com.au. [Privacy policy](https://visko.com.au/privacy) · [Terms of sale](https://visko.com.au/terms) · [Contact](https://visko.com.au/contact)

## Official source

VISKO publishes this plugin only from this repository, and its connector is always `https://visko.com.au/mcp/claude`. A copy with any other connector address isn't VISKO's. To report a security problem, see the [security policy](https://github.com/visko-creative/visko-claude-plugin/security/policy).
