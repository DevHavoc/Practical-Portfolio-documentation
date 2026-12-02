# InputUtilsHotfix: Recovering a Unity Asset Bundle During Menu Startup

## Problem

In a large Lethal Company mod profile, InputUtils 0.7.14 logged a failure to load its popover prefab. The asset file was present, but the menu Prefix later attempted to instantiate a null result and threw during menu startup. The immediate cause of the startup interruption was confirmed in the InputUtils code and log; the lower-level reason Unity could not resolve the prefab in that profile was not established. (I was just trying to play modded lethal company with my friends ;-;)

The objective was to recover the required InputUtils asset when safe, and otherwise let menu startup continue without broadly suppressing exceptions from unrelated mods.

## Technical Context

The hotfix is an independent BepInEx 5 plugin for the specific InputUtils 0.7.14 binary and Unity 2022.3 environment. It uses Harmony to guard only the reviewed InputUtils menu code paths.

```text
Menu startup
    ↓
InputUtils popover Prefix
    ↓
Hotfix guard
    ├── reuse registered bundle
    ├── recover one unambiguous loaded bundle
    ├── load the expected bundle once from InputUtils-relative path
    └── skip only the failing InputUtils Prefix when recovery is unavailable
```

The source release includes the project, build/package scripts, test fixtures, and license information. It does not include proprietary game files.

## Investigation

The supplied DLL, PDB, AssetBundle, and failing profile log were examined alongside the official InputUtils 0.7.14 source. The bundle parsed as UnityFS and contained the expected popover GameObject. The InputUtils loader normalizes asset paths, so capitalization was not a sufficient explanation for the failure.

The log showed `AssetBundle.LoadAsset` failing inside Unity's native boundary; InputUtils then returned null, and its menu Prefix passed that null to `Object.Instantiate`. That sequence confirmed the immediate null-instantiation failure while leaving native deserialization, object lifetime, interference, and memory pressure as unresolved hypotheses.

## Root Cause

Two facts were confirmed:

1. The prefab path existed in the inspected bundle.
2. The InputUtils Prefix did not check the loaded prefab before instantiation.

The immediate failure was therefore an unguarded instantiation after asset loading returned null. The evidence did not establish why Unity's `LoadAsset` failed in the affected profile, so the hotfix was designed around safe reuse/recovery plus a narrow fallback.

## Solution

The hotfix validates the installed InputUtils version and binary hash before patching. It checks the expected method signatures and verifies that InputUtils owns the target Prefixes. If the installed assembly differs, initialization stops without applying the compatibility patch.

Recovery first checks the InputUtils registry, then looks for one unambiguous already-loaded bundle with the expected name and assets. If no usable live bundle exists, it attempts to load the bundle from the InputUtils installation-relative `AssetBundles/ui-assets` path once. Successful recovery is adopted into InputUtils' own registry so subsequent calls reuse the same object.

When no valid prefab can be obtained, the guard skips only the affected InputUtils Prefix operation. Other Harmony patches and the original game method remain eligible to run. Out-of-memory failures and exceptions from unrelated patches are not treated as recoverable asset failures.

## Why This Solution

The guard is limited to the known faulty call site and an additional reviewed menu path that performs the same unsafe popover instantiation. Reusing the live bundle avoids duplicate ownership. Refusing ambiguous or live-but-invalid bundles avoids destructive unloads and duplicate loads that could invalidate references held by other code.

## Technical Decisions

### Version and binary gate

Compatibility is tied to InputUtils 0.7.14 and its reviewed binary hash. This prevents applying assumptions about private fields and Prefix signatures to unknown versions.

### Unity null semantics

Validation checks both managed null and Unity's overloaded object truth value, which can report a destroyed native object as null even when a managed wrapper remains.

### Bundle ownership

Only a bundle loaded by the hotfix and not successfully adopted is eligible for cleanup on the failed path. A recovered bundle is registered with InputUtils and retained for its normal owner lifecycle.

### Narrow Harmony scope

The plugin does not patch global `AssetBundle.LoadAsset`, `Instantiate`, or `Unload` methods. It instruments patch metadata only in verbose logging and patches the reviewed InputUtils-specific Prefix flow.

### Fallback behavior

Skipping the InputUtils popover setup can leave InputUtils remapping/popover UI unavailable, but it allows the game's menu initialization to proceed when the failure is isolated to that Prefix.

## Technical Flow

```text
Verify InputUtils version, hash, signatures, and patch ownership
                         ↓
Read registered bundle and try expected prefab
                         ↓
Search loaded bundles for one safe candidate
                         ↓
Load once from InputUtils-relative path, if safe
                         ↓
Adopt into InputUtils registry or skip only its failing Prefix
```

## Result

The user confirmed that InputUtilsHotfix 0.1.0 recovered the InputUtils bundle, restored the main menu, and allowed hosting a session with 125 plugins. The later missing TooManyEmotes audio was traced to the Vape Mod: removing Vape Mod restored the audio. This distinguishes the observed audio regression from the Hotfix behavior in that profile; it does not establish compatibility with every mod combination.

Automated checks exercised recovery, reuse, destroyed-object handling, invalid/missing bundles, ambiguous candidates, fallback scope, exception propagation, and patch ownership. The full game was not run by those automated checks. Multiplayer emote synchronization, MoreCompany UI, remapping, repeat matches, and native memory behavior were not all independently verified as part of the documented test run.

## Code example

The recovery path rejects ambiguous matches, reuses a single live candidate, and adopts the recovered bundle into InputUtils' registry so its existing owner lifecycle remains responsible for it.

```csharp
var candidates = matching.Where(HasExpectedAssets).ToList();
if (candidates.Count > 1)
    return null;

if (candidates.Count == 1)
{
    var candidate = candidates[0];
    var prefab = candidate != registered
        ? TryLoad(candidate, "already loaded bundle")
        : null;

    if (prefab)
    {
        Adopt(candidate);
        return prefab;
    }

    return null; // Do not duplicate-load or destructively unload a live candidate.
}
```

## Lessons Learned

- A present asset file does not prove that Unity can deserialize or resolve every native object in it.
- Confirm the immediate failure separately from the earlier cause that produced it.
- AssetBundle recovery must respect Unity object lifetime and bundle ownership.
- Global interception of asset APIs creates unnecessary risk for unrelated mods.
- A targeted fallback is useful only when its reduced functionality is stated clearly.

## Engineering Takeaway

For modded Unity applications, recovery should be version-gated, ownership-aware, and scoped to the failing caller. The fallback should preserve unrelated execution paths and report exactly which feature may be unavailable.
