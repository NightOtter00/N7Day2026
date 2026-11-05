# Design system

## Direction

N7 Day is presented as a fan-made broadcast console: restrained, mission-oriented structure with the stream as the primary content. The interface uses original text and CSS details rather than official franchise artwork or marks.

## Palette

- Background: `#0a0c0e` (graphite)
- Primary text: `#f4f4f1` (mission white)
- Secondary text: `#b7babc`
- Signal accent: `#e5393f`
- Dividers: `#282c2f` to `#494d4f`

## Typography and shapes

Use the system sans-serif stack (`Segoe UI`, `Helvetica Neue`, Arial). Headings are bold with tight tracking; navigation and data labels are uppercase and tracked. Frames and controls use square corners, thin borders, and a single red slash or rule for emphasis.

## Layout

The site uses a graphite header with an N7 lockup, a broadcast navigation item, and a personal fan project label. The home page pairs the event title with one wide, 16:9 Twitch player and a direct channel link. A subtle 48px grid supports the console feel without competing with the player.

At widths below 640px, the navigation label is hidden and the header reduces to the brand and project label. The home heading and channel controls scale down below 520px while the player retains its 16:9 ratio.

## Interaction and accessibility

Links retain visible keyboard focus. The Twitch embed uses the current page hostname for Twitch's required `parent` parameter, and a direct-channel link remains available when embedded playback is unavailable. Motion is limited to the channel-link hover state and is disabled for reduced-motion preferences.
