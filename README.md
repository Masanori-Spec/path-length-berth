# PathLengthBerth 1.0

[配布ZIPをダウンロード](./PathLengthBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Make calibrated dashed routes portable while keeping the original SVG shape editable.**

An SVG can specify a convenient author distance with pathLength. When its
physical length is 160 and pathLength is 100, the authored dash/gap 10/10 must
correspond to 16/16 in local geometric units. In the tested Inkscape 1.4 and
librsvg 2.60.0, the original rendered like simple attribute removal, not like the
calibrated reference. This offline tool recovers the specified dash distances
and signed phase into ordinary stroke properties. It does **not** promise to
preserve the wrong appearance of a renderer that ignores calibration.

## Use

Python 3.10+ core, no packages, network or external assets. Optional actual
native approval requires installed Inkscape CLI, librsvg 2, Cairo, GLib/GObject
and Pillow. Tested on Linux. No installation is performed.

    python3 -B pathlength.py examples/input/01-horizontal.svg my-math
    python3 -B native.py examples/input/01-horizontal.svg my-proof
    python3 -B native.py examples/input/09-two-routes.svg my-upper --id upper

New output directories only. Repeat --id for selected IDs; without --id process
all elements carrying pathLength, requiring unique IDs. A batch may use a
directory containing SVG inputs. The native tool writes one case directory per
input. Core exit 0 means MATH_EXACT (math-candidate.svg), not native approval.
Core HOLD returns 2 and receipt only; IO errors return 1. Native returns 0 if
all inputs are approved, 2 for any HOLD, 1 for execution/setup failure. Retain
the original. A partial result after a process or disk failure is unapproved.
Use only the file normalized.svg when the native receipt is
NATIVE_APPROVED or NATIVE_MATCH_NO_WITNESS.

- NATIVE_APPROVED: independent literal undashed stroke reference matches the
  candidate RGBA exactly in tested engines at 1x and 2x; at least one observable
  difference from the attribute-only removal control.
- NATIVE_MATCH_NO_WITNESS: exact render match and all selected ratios are 1.
  No compatibility improvement has been demonstrated.
- HOLD_MATH: invalid or out-of-scope SVG, nonrational geometry, nonterminating
  target decimal or another exact-model limit. HOLD_REFERENCE: no positive
  painted interval or an independent literal geometry that cannot be exactly
  represented as finite-decimal SVG. Neither supplies normalized.svg.
- HOLD_NATIVE: candidate vs reference actual raster disagreement (raw RGBA,
  including hidden channels). HOLD_SOURCE_BEHAVIOR: source has an unmodeled
  render result other than the reference or ignored control. HOLD_NO_WITNESS:
  nonidentity calibration with no observable difference. HOLD_NO_VISIBLE_EVIDENCE
  or HOLD_RENDER_ERROR also yields no normalized.svg.

## Exact scope

Valid standalone UTF-8 SVG; canvas integer 1..1024 px, matching zero-origin
viewBox or absent viewBox; static SVG/group/basic-shape tree. IDs are unique
ASCII tokens. No external references, namespaces other than SVG, stylesheet,
class, CSS variables/functions, animation, text, markers, filters, masks,
clip paths, event/script, DOCTYPE, comments, or nested SVG. Local style with the
listed literal presentation properties and priority over corresponding presentation
attributes is supported. Root and group stroke styles may be inherited. Solid
#RGB/#RRGGBB or none, literal opacity, width, cap, join, miter limit, visibility,
display are supported; normal geometric transform lists retained, no
non-scaling stroke. Target must be unfilled path/line/polyline, one open
subpath, only M/L/H/V (absolute/relative, repeated arguments), positive stroke
width, nonempty positive dash values, signed offset, numeric/px literal lengths.
No %/em or exponent. No compact adjacent number syntax. No Z/curve/arc/multiple
subpaths, coincident successive points, closed centerline or zero pathLength.
Other permitted static basic shapes are retained, not interpreted as targets.

Only rational Euclidean segment lengths, output decimals up to 12 places and
absolute magnitude at most 1e6, source 8 MB, 10,000 points per path, 128 dash
values and 128 selected elements, bounded path expansion. Some exact rational
centerlines produce recurring decimal positions for the literal reference and
are held at the native gate. Fully hidden, clipped or overpainted examples are
not promised a native visibility proof. A document-level witness does not
prove every path is separately observable. Arbitrary CSS or full SVG validation
is not claimed; use valid Plain SVG within the subset.

Exact Fraction arithmetic: L is local geometric length, P=pathLength>0,
r=L/P. Multiply each dash and offset by r, leaving original path, geometry
and stroke-width unchanged. Because modulo commutes with positive scaling,
physical pattern boundaries are preserved even for negative offsets and odd
arrays. The exact result removes pathLength only from chosen shapes and
writes local overriding dash attributes. Other elements/attributes and their
tree order are retained; XML prefix, formatting and byte identity are not.
Future edits no longer automatically recalibrate dash length: keep the original
and rerun. See docs/METHOD.md and docs/SOURCES.md.

The native reference enumerates original painted intervals in author units,
maps the endpoints and intermediate corners into one compound path with
undashed subpaths, and verifies candidate intervals independently. Nonzero
interval equality is not a complete assertion about every rasterized cap or
join at coincident boundaries. Even mathematical equivalence can fail native
rendering. Only exact tested RGBA comparison accepts the editable SVG. Raw
channel and reconstructed premultiplied differences are reported. No guarantee
about future renderer versions, GPU/browser output, printing, different
scales/AA, or ICC/color management.

## Verification

See examples/native/summary.json and per-case receipts, examples/oracle.json
and overview.png. 30 original geometric SVGs: 7 observed improvements, one
identity match, 15 math holds, two reference holds, four actual rendering
holds, one nonidentity no-witness hold. 1,150 seeded independent geometry cases
(1,022 exact / 128 deliberate nonterminating holds), 26,705 phase cells and
13,341 painted intervals; exact selected-ID isolation and 3 wrong-model
controls. Approved files: 9 selected shapes; 2,035,360 RGBA pixels matched to
the independent literal reference across the two scales in both renderers.
29,138 source-vs-reference changed pixels among the approvals; 44 actual
source-versus-attribute-removal observations with visible calibration
differences across all renderable cases. These counts are pixel positions
over multiple independent engine/scale comparisons, not physical display pixels.

In 04-pythagorean, the candidate differed at a corner (12/32 pixels at two
scales per engine, maximum premultiplied channel delta 255). 07-polyline-transform
had 50 changed pixels at 2x per engine, delta 1. 10-large-phase differs around
a terminal dash boundary (36/144 pixels, delta 98). 12-transparent-aa had 63
changed pixels at each scale per engine, delta 2. All were held; the first and
third differences are not dismissed as minor AA rounding. The 13-reference-recurring
candidate's mathematical dash distances are exact but literal endpoint
coordinates require recurring decimals; HOLD_REFERENCE. 30-obscured produces
no visible witness despite a nonidentity ratio and remains HOLD_NO_WITNESS.

    bash tests/verify_release.sh replay-proof

The replay script regenerates the synthetic sources, independent oracle,
native PNGs and visual overview, verifies the complete archived output tree
byte-for-byte, and checks CLI success/hold behavior. No network or account.
Original code and examples MIT; optional native dependencies retain their
own licenses, see licenses and docs/SOURCES.md.
