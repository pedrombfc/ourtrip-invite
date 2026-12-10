# ourtrip invite page

The page friends see when they open an ourtrip invite link
(`https://pedrombfc.github.io/ourtrip-invite/?t=<token>`).

It asks the ourtrip backend for the invite (`invite_link`) with the public
key that also ships in the app, shows the trip, and opens the app with
`ourtrip://join/<code>`. Nothing else about the trip is public.

Source lives in the ourtrip app repository (`web/invite/`); this repository
only publishes it with GitHub Pages. Font: Plus Jakarta Sans (OFL, see
`fonts/OFL.txt`).
