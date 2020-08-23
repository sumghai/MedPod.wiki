The MedPod is balanced with respect to [its source material](https://en.wikipedia.org/wiki/Elysium_(film)) and a typical RimWorld playthrough. As such, the mod is already configured in the manner in which it is meant to be played, and no mod options are provided for ease of gameplay.

However, knowledgeable users may wish to adjust the performance of their MedPod(s) to their own liking. This can be done through [XML PatchOperations](https://rimworldwiki.com/wiki/Modding_Tutorials/PatchOperations), which is safer than directly editing the mod's XML defs.

## MedPod.CompProperties_MedPodSettings
Each type of MedPod has a `MedPod.CompProperties_MedPodSettings` Comp, with the following parameters:
Parameter|Description|Unit|Default Value
-|-|-|-
`maxDiagnosisTime`|How long it takes for this MedPod to diagnose a patient|seconds (s)|5
`maxPerHediffHealingTime`|How long it takes (on average) for this MedPod to treat each medical condition on a patient.<br><br>Note that this is scaled according to the severity of the condition - for instance, less severe injuries will take less time to treat.|seconds (s)|10
`diagnosisModePowerConsumption`|The amount of power this MedPod will draw from the power grid while operating in Diagnosis mode.|Watts (W)|500
`healingModePowerConsumption`|The amount of power this MedPod will draw from the power grid while operating in Treatment mode.|Watts (W)|2000

For example, the `MedPodLux` variant has custom values specified to make it run faster at the cost of higher power consumption:
```
<li Class="MedPod.CompProperties_MedPodSettings">
    <maxDiagnosisTime>3.75</maxDiagnosisTime>
    <maxPerHediffHealingTime>7.5</maxPerHediffHealingTime>
    <diagnosisModePowerConsumption>750</diagnosisModePowerConsumption>
    <healingModePowerConsumption>3000</healingModePowerConsumption>
</li>
```

Whereas the regular `MedPodStandard` version leaves the parameters unspecified, which automatically causes the MedPod to fall back to their default values:

```
<li Class="MedPod.CompProperties_MedPodSettings">
    <!-- Use default values -->
</li>
```

## Rationale for the current default values
* The diagnosis and healing times are based on the author's observation of the MedPods used in the [_Elysium_ (2013) film](https://en.wikipedia.org/wiki/Elysium_(film)), where diseases and injuries ranging from skin cancer and leukemia to faces completely shredded by grenades were diagnosed and healed in less than a minute, accounting for variations in the speed of the film's narrative.
* Diagnosis mode currently only uses around 500 W, as it simply scans the patient at a power level and resolution comparable to that of a _Star Trek_ tricorder
* Treatment mode currently only uses around 2000 W, as the fictional Atomic Cellular Regeneration technology stimulates and guides the patient's body to heal at a vastly accelerated rate, and _**does not**_ convert energy to matter in the case of regenerating missing organs and body parts.

## But if you really, really insist...
Should you wish to tweak these values yourself, the recommendation is for players to create their own personal tweaks mod, and include a patch file targeting the MedPod mod that points to the specific MedPod model(s) (e.g. `MedPodStandard` or `MedPodLux`) to be modified.