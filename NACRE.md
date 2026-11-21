This branch is Smithay `907cdaa7`, the revision niri 26.12 uses, plus one Nacre-only change for Lamella.

(NN0053): `OutputDamageTracker` drops an element's damage where opaque elements above it hide it,
unless a framebuffer effect is present, so a video wallpaper frame no longer redraws the opaque
windows over it. Carry it forward (or upstream it) when this branch is dropped.
