# This page has moved

The Leader Accelerator for Convene page now lives in `mreevesdecker/training` at https://training.systemandsoul.com/convene/. This repo only redirects there.

---

# Leader Accelerator — Convene × System & Soul

Landing page mockup for the Leader Accelerator, positioned for Convene members (CEOs, C-suite executives, and key leaders).

**Status:** Working draft for internal review and the Convene conversation. Not approved for public marketing use.

---

## Deploy to GitHub Pages

1. Create a new repository (e.g. `leader-accelerator`). Public is required for free GitHub Pages.
2. Upload `index.html` to the root of the repo. That's the only required file.
3. Go to **Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch**. Pick branch `main` and folder `/ (root)`. Save.
5. Wait about a minute. Your page will be live at:

   `https://<your-username>.github.io/<repo-name>/`

That's it — it's a single self-contained file. No build step, no dependencies, no framework.

To update it later, edit `index.html` in the repo (or re-upload) and Pages redeploys automatically.

---

## What's in this folder

| File | Purpose |
|---|---|
| `index.html` | The entire page — HTML, CSS, and JS in one file. |
| `README.md` | This file. Safe to delete. |

---

## Things to know before you share the link

**The logos are hot-linked.** The Convene and System & Soul logos load directly from `convenenow.com` and `systemandsoul.com`. This works, but if either site moves or renames those image files, the logo silently breaks. Before this goes anywhere important, download both logos, drop them in an `/img` folder in the repo, and point the four `<img>` tags at the local copies instead.

**The page is set to `noindex`.** Search engines are told not to index it. That's deliberate for a draft you're sharing with a partner. Remove the `<meta name="robots" content="noindex, nofollow">` line when you want it publicly discoverable.

**The CTAs don't go anywhere.** Every "Start for $299/mo" button is `href="#"`. Point them at your HubSpot checkout, a meeting link, or a form before anyone real clicks one.

**Content that still needs your sign-off:**

- *Cascading Communication* (Effective Communication track) — a tool name I proposed. Confirm it's real.
- The Gallup "1 in 10 managers" stat — verify the source and wording.
- Convene member bonuses (Diagnostic, Leadership Pulse, advanced resources) — confirm these are committed.
- "the special rate" in the pricing block currently sits next to a standard $299. Either add a member number or soften the wording.
- Third-party frameworks (Hedgehog / Jim Collins, Zone to Win / Geoffrey Moore, Fierce Conversations / Susan Scott) are named and attributed. Worth a legal read before public use.

---

## Custom domain (optional)

If you'd rather it live at something like `leaderaccelerator.systemandsoul.com`:

1. In **Settings → Pages → Custom domain**, enter the subdomain.
2. At your DNS provider, add a `CNAME` record pointing that subdomain to `<your-username>.github.io`.
3. Tick **Enforce HTTPS** once the certificate provisions.
