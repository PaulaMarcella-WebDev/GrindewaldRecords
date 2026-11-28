# Grindewald Records — website

A static, single-page site. No build step and no dependencies.

## Design
- Stark black and white, styled like an art gallery's site. Colours: `#0A0A0A` background, `#F5F5F2` text, `#8E8E89` muted text, `#2A2A28` lines.
- Font: Inter Tight (300/400/500) from Google Fonts.
- Sections: a full-screen opening section (small wordmark, "Index" link, a slowly spinning line-drawn vinyl record, "Birthday songs / Powered by AI"), an index of releases (GR 001–004 with Listen links), and a footer (© Grindewald, Spotify, Instagram).
- Keep the copy minimal on purpose: the project is ironic and gives away very little.

## To do
- Swap the `href="#"` placeholders for real release, Spotify and Instagram links.

## Deploy on Vercel
- **Dashboard:** push this folder to a Git repo, then go to vercel.com/new, import the repo, choose Framework "Other" and deploy. No settings needed.
- **CLI:** run `npx vercel` in this folder (and `npx vercel --prod` for production).
