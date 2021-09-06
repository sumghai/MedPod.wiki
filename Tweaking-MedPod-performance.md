The MedPod is balanced with respect to:
* Its source material, the 2013 science fiction film [_Elysium_](https://en.wikipedia.org/wiki/Elysium_(film))
* Other mods from the _Lethe: Lost Technologies of the United Colonial Federation_ series (e.g. Replimat)
* A typical RimWorld playthrough, where players are expected to take some time before reaching the Spacer/GlitterTech technology level

As such, the mod is already configured in the manner in which it is meant to be played, and no mod options are provided for ease of use.

However, knowledgeable users may wish to adjust the performance of their MedPod(s) to their own liking. This can be done through [XML PatchOperations](https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations), which is safer than directly editing the mod's XML defs.

## MedPod.CompProperties_MedPodSettings
Each type of MedPod has a `MedPod.CompProperties_MedPodSettings` Comp, with the following parameters:

Parameter|Description|Unit|Default Value|Max Allowed Value
-|-|-|-|-
`maxDiagnosisTime`|How long it takes for this MedPod to diagnose a patient|seconds (s)|5|30
`maxPerHediffHealingTime`|How long it takes (on average) for this MedPod to treat each medical condition on a patient.<br><br>Note that this is scaled according to the severity of the condition - for instance, less severe injuries will take less time to treat.|seconds (s)|10|30
`diagnosisModePowerConsumption`|The amount of power this MedPod will draw from the power grid while operating in Diagnosis mode.|Watts (W)|8000|(none)
`healingModePowerConsumption`|The amount of power this MedPod will draw from the power grid while operating in Treatment mode.|Watts (W)|32000|(none)

For example, the `MedPodLux` variant has custom values specified to make it run faster at the cost of higher power consumption:
```xml
<li Class="MedPod.CompProperties_MedPodSettings">
    <maxDiagnosisTime>3.75</maxDiagnosisTime>
    <maxPerHediffHealingTime>7.5</maxPerHediffHealingTime>
    <diagnosisModePowerConsumption>12000</diagnosisModePowerConsumption>
    <healingModePowerConsumption>48000</healingModePowerConsumption>
</li>
```

Whereas the regular `MedPodStandard` version leaves the parameters unspecified, which automatically causes the MedPod to fall back to their default values:

```xml
<li Class="MedPod.CompProperties_MedPodSettings">
    <!-- Use default values -->
</li>
```

Notes:
* [Time in RimWorld isn't quite the same as time in the real world](https://rimworldwiki.com/wiki/Time) - for instance, the default average hediff healing time of 10 seconds is actually ~15 in-universe minutes as experienced by the pawn within the game world. This is actually already far slower than how the MedPod from _Elysium_ film runs, but is (again) chosen as the default value as a balance between gameplay and accuracy to the source material.
* `maxDiagnosisTime` and `maxPerHediffHealingTime` are **hard-capped at 30 seconds**; if you try to specify a longer diagnosis or per-hediff healing time, you will see a Warning in the game's Debug Log.

## If you really, really insist...
Should a player wish to tweak these values themselves for "game balance" reasons, the recommendation is to create your own personal tweaks mod, and include a patch file targeting the MedPod mod that points to the specific MedPod model(s) (e.g. `MedPodStandard` or `MedPodLux`) to be modified. 

Specifics are left as an exercise for these players.