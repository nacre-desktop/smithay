This branch is based on Smithay `ff5fa7df` with three upstream session-lock fixes for nacre-niri:
[8d33fec901](https://github.com/Smithay/smithay/commit/8d33fec9015820097185ebf7d9cd2029f61933f6),
[70f04625a9](https://github.com/Smithay/smithay/commit/70f04625a9d17813192541e332caf6f2bd72f275), and
[fea33c8f16](https://github.com/Smithay/smithay/commit/fea33c8f163a8bf820f1ce97947fbff44747e55d).
This branch is temporary and will be dropped when nacre-niri moves to a niri release that includes them.

Nacre-only change, not upstream (NN0053): `OutputDamageTracker` drops an element's damage where opaque
elements above it hide it, unless a framebuffer effect is present, so a video wallpaper frame no longer
redraws the opaque windows over it. Carry it forward (or upstream it) when this branch is dropped.
