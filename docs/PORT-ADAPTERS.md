# Owned-port adapters

These tools join our Grilling port to separately downloaded author inputs.
They create user-local files. They do not modify a server or publish author
archives.

For the current public route, use
[the public-minimal installation](FAMILY-ASSEMBLY.md#public-minimal-installation-grilling--cookery-only):
the active profile is declared in `adapters/public-minimal.json` and
`adapters/cookery-public-minimal.json`. The complete installation remains
Grilling BP/RP plus locally adapted Cookery BP/RP; IE, TACZ and the full family
are not prerequisites. Scoped native handlers/inventories and saved-world
upgrade/restart/rollback are recorded in [current validation](validation-public-minimal.json);
human input, rendering/audio and multiplayer are unobserved.

[The pinned G212 full-family route](FAMILY-ASSEMBLY.md#current-g212-installation)
remains available as an explicit optional integration. The examples below
document historical reproduction paths and optional IE/TACZ integrations,
not the current public entry point. Reproduce historical outputs with their
original toolchain and explicitly selected descriptors, not current defaults.

## Historical Cookery 1.6.4 with Grilling 2.8.203

The G203 descriptor pins Grilling source commit `c879943b`, both runtime tree
hashes, the board API declaration, and each copied helper hash. Build the G203
input from that reviewed public Grilling checkout:

```sh
python3 tools/build_grilling_input.py \
  --source /path/to/kaleidoscope-grilling-unofficial \
  --descriptor adapters/cookery-1.6.4-grilling-2.8.203.json \
  --output /path/to/local-inputs/grilling-2.8.203.zip
```

Then provide the original Cookery 1.6.4 `.mcaddon` as a separate local input:

```sh
python3 tools/install_cookery_from_descriptor.py \
  --cookery /path/to/original-cookery-1.6.4.mcaddon \
  --grilling /path/to/local-inputs/grilling-2.8.203.zip \
  --output /path/to/local-output/cookery-g203.mcaddon
```

The adapter preserves Cookery's existing pack UUIDs and raises both pack
versions to `[1, 6, 20002]`. Its code calls the existing Core installer. The
output archive and receipt are local build products, not a public Cookery
release.

## Cookery 1.6.4 with the G205 source candidate

The G205 descriptor pins Grilling source commit
`83026c0bb41fa6574e50a9b5a61cfb3b473bc59c`, its Git and runtime tree hashes,
the board API declaration, and every copied Core helper hash. Rebuild the
Grilling input from that clean checkout:

```sh
python3 tools/build_grilling_input.py \
  --source /path/to/grilling-guide-perf-source-r1 \
  --descriptor adapters/cookery-1.6.4-grilling-2.8.205.json \
  --output /path/to/local-inputs/grilling-2.8.205.mcaddon
```

Then use the original Cookery 1.6.4 archive and the G205 descriptor:

```sh
python3 tools/install_cookery_from_descriptor.py \
  --cookery /path/to/original-cookery-1.6.4.mcaddon \
  --grilling /path/to/local-inputs/grilling-2.8.205.mcaddon \
  --descriptor adapters/cookery-1.6.4-grilling-2.8.205.json \
  --output /path/to/local-output/cookery-g205.mcaddon
```

This source candidate has not been admitted as a public Grilling Release or as
a full-family/client-tested combination. Its reviewed Core helper files match
G203 byte-for-byte, and the current local rebuild has the same Cookery archive
hash; it therefore remains version `[1, 6, 20002]` rather than receiving a
version-only bump.

## Immersive Eating first-person compatibility

For users who also install Immersive Eating 1.1.0, the optional compatibility
export reads that author archive's player definition and first-person
controller, plus the current Grilling controller. It writes only a composed
controller file and receipt:

```sh
python3 tools/export_ie_grilling_compat.py \
  --ie /path/to/original-immersive-eating-1.1.0.mcaddon \
  --grilling /path/to/local-inputs/grilling-2.8.203.zip \
  --output /path/to/local-output/ie_grilling_first_person.render_controllers.json
```

The generated file is checked against the reviewed output hash. It is not a
standalone pack; include it only in a local compatibility build that also
contains the original Immersive Eating pack. The tool does not redistribute
Immersive Eating files.

These source and hash checks prove that the local transformations match the
pinned inputs. They do not prove Bedrock engine behavior, rendered client
results, or full-family parity with LIVE.

To reproduce the earlier G205 export, use the toolkit `v0.5.0` checkout and
its `adapters/ie-grilling-2.8.205.json` with the matching G205 Grilling input.
The G205 and G203 controller bytes and generated controller hashes match.
The current export command defaults to the G203 descriptor and checks its
exact Grilling archive hash.

## Cookery guide startup receiver (G205, toolkit 0.6.0)

Use `adapters/cookery-1.6.4-grilling-2.8.205-guide-startup.json` with the normal installer command and `tools/install_cookery_from_descriptor.py` to reproduce the earlier local version 1.6.20003. This runs the G205 adapter first, then applies the Core-owned startup stage. Its original helper hash, receiver operations and output remain unchanged.

## Cookery incremental guide decoding (G205, toolkit 0.7.0)

The historical 0.7.0 local source candidate uses
`adapters/cookery-1.6.4-grilling-2.8.205-guide-decoding.json`. It repeats the
same G205 and receiver operations, but copies the new Core-owned incremental
decoder into the existing helper destination. Cookery BP/RP and their modules
become `[1, 6, 20004]`; the author pack UUIDs and existing save keys stay the
same. The descriptor's receiver preimages, postimages and operations match the
0.6 startup descriptor exactly. The SDK remains 0.1.0.

```sh
python3 tools/install_cookery_from_descriptor.py \
  --cookery /path/to/original-cookery-1.6.4.mcaddon \
  --grilling /path/to/pinned-grilling-2.8.205.mcaddon \
  --descriptor adapters/cookery-1.6.4-grilling-2.8.205-guide-decoding.json \
  --output /path/to/private-output/cookery-g205-decoding.mcaddon
```

Keep the generated archive and receipt outside this repository. This source
build does not prove full-family, saved-world or client acceptance.

## G206 selected player presentation

G206 transports both hands through four player properties and public player
variables. The selected complete player must apply its presentation extension;
replacing only the Grilling archive leaves the new attachables without readers.

Use the exact public Grilling source checkout pinned in
[`ie-grilling-2.8.206.json`](../adapters/ie-grilling-2.8.206.json), and obtain the
original IE1.1.0 archive separately. The local tool calls Grilling's canonical
`tools/compose_held_player.py`; the server integration uses the same composer.

For the historical G207 or G208 family recipes, build the matching IE input
from Core `64ddb63914d34b6416f5be4246aade800191ad22` or `v0.24.0`, respectively.
The current player presentation installer defaults to the G212 descriptor.

```sh
python tools/build_grilling_input.py --source /path/to/grilling-source \
  --descriptor adapters/cookery-1.6.4-grilling-2.8.206-command-context.json \
  --output /new/Grilling-2.8.206.mcaddon
python tools/install_player_presentation.py --ie /inputs/original-ie.mcaddon \
  --grilling /new/Grilling-2.8.206.mcaddon \
  --grilling-source /path/to/grilling-source --output /new/ie-g206.mcaddon
```

The output is a user-local IE1.1.20002 pair. It retains the author's pack and
module UUIDs, scripts, assets and save ownership. Grilling remains the sole BP player owner. It
extends the original RP player, combines the existing first-person arm
controller in place, advances both manifest/module versions and pins Grilling.
Only the BP minimum engine context advances to1.26.60. Select this IE pair above
Grilling in both pack lists; retain the other required original inputs.

The canonical Grilling composer can produce a28-property TACZ source preview.
This installer currently supports the selected LIVE combination without TACZ.
A complete TACZ installation also needs one behavior-player owner and verified
left-arm animation routing; these are separate from merging the two player JSON
files. The optional TACZ source preview is not admitted by this descriptor.
Original and generated author archives never belong in public Releases.
Source checks do not establish real first-person, food, sound or multiplayer
acceptance.

## IE source-only arm references

`tools/install_player_presentation.py::source_only_ie_arm_resources` accepts
resource paths and an optional archive RP prefix. It returns only the present
`java_grip_aligned_arms.animation.json` and `rig_solved_arms.animation.json` paths
under `animations/kaleidoscope_immersive_eating/`. The IE archive adapter omits
these unused reference files from its adapted runtime output and records them
separately from preserved author files. Original archives remain unchanged.

Retained complete IE inputs use the same function before normal output creation.
This operation does not replay player composition or alter other animation bytes.
The selected author input and supported callers must be reviewed when they change;
arbitrary external commands requesting the omitted animation IDs lose those IDs.
No client loading-time improvement has been established.

## Shared motorcycle presentation input

`tools/install_player_presentation.py::compose_players` accepts `riding` (the
OTC local export directory), `render_controller` (the effective controller
bytes), and `render_controller_path` (its original `RP/render_controllers/...`
path). If the host supplies only FP, pass `native_render_controller` from the
selected engine; host entries win by controller name. Supply `behavior_player`
to extend an already composed complete BP/RP pair, retaining accepted IE/TACZ
changes. This calls the same pinned Grilling composer with
`--composed-behavior`; it does not repeat the original TACZ merge.

Install every returned `BP/` and `RP/` file into that same selected pair. The
result includes the player property, player resource definition, geometry,
animations, controllers and local native license. Taking just the resource
player disconnects the feature. The original exact clean-source commit/tree
pin remains required. Pair selection, fresh release identities and admission
remain the caller's existing responsibilities; this source change selects no
new pack or version. No test, client observation or deployment was performed
for this wiring. OTC's `docs/PLAYER-RIG-PROTOTYPE.md` owns the gameplay mapping
and remaining FP/skin limitations.

## Shared first-person left-arm request

`tools/install_player_presentation.py::compose_first_person_arm_request`
accepts the **effective** resource-player JSON and its
`controller.render.player.first_person` JSON as bytes, and returns both files.
The optional keyword `request_variables` accepts a nonempty sequence of distinct
lowercase `variable.<name>` identifiers. It defaults to
`("variable.senluo_fp_left_arm_request",)`, preserving existing callers.
It appends a per-render `=0.0;` reset for each channel to
`pre_animation`, then ORs those variables into the existing `leftArm` and
`leftSleeve` visibility conditions. Original right-arm conditions, map/eating
conditions, geometry, animation aliases and gun-controller routing are retained.
Each action owns its channel, so one action stopping cannot clear another
action's request. A retained single-channel pair can gain channels without
duplicating its resets or OR terms. Composition is additive: existing channels
are preserved, and the caller supplies its current providers together.
Passing a complete retained pair again preserves its bytes; passing only half
of an already composed pair fails instead of silently leaving it unconnected.

An active animation may write its own variable in its complex `blend_weight`
expression and return its ordinary blend value. Its owner must supply finite
duration, its applicable first-person and held-item conditions, and the existing stop path. This
helper supplies visibility only; it does not create a pose, server property,
saved state, interval or additional player definition.

The producer must install **both** returned files in the selected owner and
advance the affected pack pair through the existing release planner. Editing a
lower-priority player or controller does not connect the effective renderer.
Existing pinned recipes do not invoke this new helper automatically and retain
their prior output identities. A new consumer must call it explicitly while
building its newly identified output.

Source tests cover independent requests, resets, preservation, upgrading a
retained pair and rejecting a disconnected partial pair. The assignment and
boolean expressions execute in their shared JavaScript subset; this does not
test Molang scheduling. A local check on an actual composed player/controller also preserved all
other parsed fields without changing input files. These are composition checks,
not installation or client-rendering results. The selected
[official Molang reference](https://github.com/Mojang/bedrock-samples/blob/15701fa9c13923f12662984c32c124327e40e3d3/documentation/Molang.html#L752)
puts `pre_animation` before animation/render-controller processing; it does not
guarantee the relative order of an injected clip's `blend_weight` and visibility
evaluation. Same-frame transfer, pose and visible stopping remain unobserved.

The same function accepts optional `child_parts`, a dictionary from new mesh
bone to original visibility bone. A local producer can read this directly from
the `part_visibility` field of OTC's `player-rig-source.json`. It first adds the
arm requests, then gives each child the final matching parent condition, in
rule order (including `*`). Forearms follow Arm, cuffs follow Sleeve, shins
follow Leg and trouser sections follow Pants independently. Thus an FP
controller's hidden legs stay hidden; a sleeve never borrows the skin's gate.
Only controllers using `Geometry.default` in the supplied document are extended;
gun and armor controllers remain unchanged. Recomposition refreshes these
child rules after a new request channel, without accumulating entries.
The ordering follows the [official render-controller reference](https://github.com/Mojang/bedrock-samples/blob/15701fa9c13923f12662984c32c124327e40e3d3/documentation/Animations.html).

This is visibility composition, not geometry selection or pose installation.
It leaves the player's geometry and `Texture.default` alone and does not load
OTC's local geometry/poses or its baked `source_frame_offsets`. Those already
belong to the generated model/pose pair and must not be applied a second time.
The effective player's `Geometry.default` currently resolves to the native
`geometry.humanoid.custom`; attaching forearm poses there cannot create the
missing joints. Switching it to either generated variant still requires an
observed native classic/slim/custom-skin selection contract. Static pivots,
skin PNG dimensions and a default classic choice do not supply that contract.
Existing callers omitting `child_parts` retain their prior outputs. This source
extension alone does not release or install a new game pack.

## TACZ workbench face adaptation (2026-11-11)

The complete author replay calls `install_tacz.adapt_files`, which owns these
two bounded author geometry adaptations. They are not a deployment overlay,
a pack-combination exception, or a replacement with the unfinished TACZ port.
The author archive and the three restored gun-model sources remain unchanged.
Both workbench input files are pinned by their complete original SHA-256.

- `geometry.gunsmith`, `bone` cube 2: the mat's differently textured up/down
  planes are only 0.00918 model units apart. Retire only the desk-hidden down
  face. Preserve its up UV, size, origin, pivot, rotation and outline.
- `geometry.attachmentblock`, `bone` cube 0: its up/down/east/west UV regions
  are completely transparent. The opaque north/south rim faces, rather than
  those transparent faces, lie at +/-8.015 after the author rotation. They
  overlap the base's endcap area at +/-8.01, and the casing side area at
  +/-7.99. Their gaps are 0.005 and 0.025 model units. Extend only this rim's
  local Z bounds by 0.045 per end, placing the opaque faces at +/-8.06. The
  local origin Z becomes -8.93789 and size Z 16.09; all UVs, inflate, other
  axes, pivots, rotations, textures, materials and other geometry stay intact.
  This deliberately changes only the rim's outer span by 0.09 model units
  (0.005625 blocks), not the whole machine.

The source relation is established by the original author model and texture
alpha, using the Java SimpleBedrockModel loader's mirrored-X/ZYX convention.
The Java `gun_smith_table` and `attachment_workbench` models retain the same
thin mat and sloped rim construction. This is a source-level depth-conflict
repair, not evidence of an accepted Minecraft picture. No automated tests,
fixtures, native/gameplay probes, client checks, deployment, or remote writes
were performed for this adaptation. A normally regenerated complete pair
needs a fresh paired runtime identity from its caller before installation.

## Optional TACZ test profile

Toolkit0.10 adds a separate local installer for the reviewed TACZ1.0.3 input.
It uses the original author archive and the same G206 source pinned by the IE
adapter. Obtain the original TACZ archive from its author; it is never a public
Core release asset.

```sh
python tools/install_tacz.py --tacz /inputs/original-tacz.mcaddon \
  --ie /inputs/original-ie.mcaddon --grilling /new/Grilling-2.8.206.mcaddon \
  --grilling-source /path/to/grilling-source --output /new/tacz-g206.mcaddon
```

The local output is a paired TACZ1.0.20004 with original UUIDs and script APIs.
It contains the complete28-property player, Grilling's public held variables,
85 left-arm animation repairs, the repaired original53-bone model, the shared
IE/G first-person controller and a normal-skeleton offhand route. The legacy
push flags become the equivalent modern block-only push component; two AWP
`panel` typos become `pane`. Original gameplay logic, textures, other bones and metadata
are retained; startup string preparation is described below. Source tests are separate from real gun, hand, sound and eating
acceptance.

Use [`owned-t194-g206-w180-tacz-test.json`](../adapters/owned-t194-g206-w180-tacz-test.json)
only as an optional isolated test profile. Disable the raw TACZ pair; place the
adapted pair above Grilling and IE. The assembler checks the exact hashes of
both BP player definitions and refuses an unreviewed duplicate or reversed
priority. The composed TACZ player is the selected effective owner; unchanged
G206 supplies the lower-priority four-property definition. Private full-family
testing must also put the adapted TACZ RP above its private player overlay.
This profile does not automatically enable TACZ on LIVE.

The minimum engine for the adapted TACZ pair is1.26.60. Its original
`@minecraft/server`1.18.0 and `@minecraft/server-ui`1.3.0 requirements remain;
the GameTest module used by isolated validation is not part of the output.
Keep a complete stopped-world backup before switching player definitions.

## TACZ startup table preparation

Toolkit0.11 prepares13 fixed string-table rotations from the exact author input
before writing the local pair. The [obfuscator documentation](https://github.com/javascript-obfuscator/javascript-obfuscator#stringarrayrotate)
describes this as a fixed generated shift; its RC4 decoders otherwise repeat
substantial startup work. The recipe pins each script preimage, both changed
byte spans, rotation, table count and exact output hash. The tool never executes
author scripts. Original decoders, imports, event subscriptions and gameplay
code outside those two spans remain byte identical.

The reviewed preparation preserves6016 encoded table entries and all5673
unique literal decoder calls checked against the original post-bootstrap
state. This equivalence check does not replace the actual engine performance
gate, saved-world checks or client gun/eating evidence. The failed20003
performance record remains [unchanged](validation-0.10.0.json).

On BDS1.26.60.6, the public12 saved-world first-load/restart run passed all
six gameplay/save flows and read all28 properties in each flow. Sustained
Watchdog Slowdowns were zero in both complete windows, compared with78 in the
retained20003 failure. Original player records and world property keys/types
were unchanged, with zero installed drift. This is public12 evidence only;
private57, actual TACZ rollback, rendered gameplay, audio and real viewers remain
unverified. See [the0.11 validation record](validation-0.11.0.json).

## Historical TACZ client-resource composition (toolkit 0.17)

The historical [descriptor](../adapters/tacz-1.0.3-grilling-2.8.206.json)
uses the canonical Grilling PR334 composer. Its `composer_source` pins the tool
separately from the unchanged Grilling206 archive's `grilling.source` provenance.
Pass the clean checkout of `composer_source.commit` to `install_tacz.py
--grilling-source`. For `verify_archive_portability.py`, retain the original
Grilling206 checkout for `--grilling-source` and supply the corrected tool checkout
with `--composer-source`.

TACZ20006 replaces equipment queries inside constant cubic keyframes with a
separate left-arm animation's blend weight. Controller state timing and all
original keys/curves are retained; effect events run on the original animation
only. Four undeclared pistol walking aliases now use the author's existing
`animation.default.fp.walk`; missing generic/G3 casings and muzzle smoke use
existing `krep:762shell` and `krep:muzzlesmoke`.

The source archive contains no `animation.humanoid.slide`. Its dead G36
third-person route is removed while keeping the existing hold pose, movement
state and transitions. A new third-person sliding pose has not been restored.
This does not address other addons' HUD, geometry, crafting or voxel-shape errors.
Native client rendering, audio and saved-world acceptance remain separate gates.

## TACZ client-resource batch (toolkit 0.18)

Toolkit 0.18 produced TACZ20007 using the same original TACZ/IE and Grilling206 runtime inputs.
The canonical composer pin advances to Grilling PR335. Its oil-pot predicates
run in the existing entity update, while preview animation weights read local
variables initialized to zero. Native property schemas and save identities stay
unchanged.

The author HUD keeps its layout and transparent background using the native
image control type. Form titles use boolean comparisons, and button text color
uses the native `$default_text_color` variable. The missing block catalog format
is explicit.

Obtain the exact seven original source sounds listed in the current descriptor,
then pass `--source-sounds` to `install_tacz.py` and
`verify_archive_portability.py`. Each supplied file must match its pinned SHA256;
source repository, commit and Git blob identity are retained in the descriptor.
The source files remain local and are never in the toolkit publication allowlist.
The installer corrects14 distinct path references, restores7 files and retires23
broken registrations for unimplemented guns. Existing sound volume/pitch and
animation event times are retained. Listening and rendered client acceptance are
not inferred from these resource checks.

## Original TACZ gun appearance and hit lifecycle

That historical descriptor produces TACZ20010. The SkinPack author identifies four
reskinned guns: Glock17, AKM, UZI and Type81. Restore their four original Bedrock
textures with the three corresponding pre-SkinPack cosmetic models. Their item
icons and all138 animation/controller files are unchanged between the source
editions. The original Bedrock 1.0.2 translation pages have been removed; the
descriptor explicitly records a public mirror and its exact archive identity,
without claiming a currently verified official author download. Only the seven
listed cosmetic files are selected; no old code or manifest enters the output.
Java gun textures were rejected because their model UVs differ from this port.

Use the source files listed under `restored_sound_files`, `restored_texture_files`
and `restored_model_files` in one local directory with their relative paths,
then pass `--source-assets` to the existing installer and portability command.
The manifest drops the removed SkinPack label while preserving translator credit.
The selected current 1.0.3 script sources and save identities remain unchanged
except for one native-boundary target check in the projectile-hit callback.
An already removed hit entity is skipped before `matches` or health access,
using `isValid()` from the declared server1.18 API. The actual author-module
regression reproduces the old failure and compares normal damage after repair.
Source regression is separate from native BDS and rendered client acceptance.

The current texture correction maps `textures/nothing` to the original
`textures/ikon/empty` asset in82 attachables. The original geometry uses a
texture mesh for the otherwise hidden ordinary held-item plane. The referenced
`nothing` file is absent; the existing1x1 empty pixel is fully transparent.
Only the texture path changes: actual gun models, item icons, render controllers,
animation, material and all texture bytes remain unchanged. The clean-author
archive regression verifies all affected attachables and their shipped target.

## TACZ projectile region adaptation (toolkit 0.40)

The active [installer descriptor](../adapters/tacz-1.0.3-grilling-2.8.212.json)
now selects TACZ BP/RP 1.0.20032 and the existing original archive pin.
`install_tacz.adapt_files` uses `remove_projectile_tick_world` to remove the
forced ticking-region component from the author's bullet definitions. It
preserves projectile speed, gravity, collision, damage, hit events and the
existing script cleanup. Bullets that never had this component keep their bytes.
There is no second cleanup timer or per-bullet ID registry.

The separate `repair_bullet_function_panes` option corrects `glass_panel` and
`stained_glass_panel` in the existing function. That fixes a parse warning;
it is not evidence of the firing-lag cause. Older descriptors that do not
select these two repairs retain their previous output behavior.

Source regressions and archive comparison establish the narrow changes.
Native generation, hits and cleanup require an isolated functional observation.
Only comparable engine/chunk measurements can support a performance claim;
startup preparation, averages without an idle baseline and external A/B results
do not establish an improvement on the installed server. Core still emits
user-local adapted outputs and does not distribute complete author scripts.
