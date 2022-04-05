By default, MedPods automatically heal virtually all diseases, injuries and other hediffs considered to be "bad", while ignoring hediffs that give positive effects (such as drug highs).

However, due to the myriad of ways mod authors may (sometimes improperly) design their mods, MedPods may sometimes treat and/or ignore the wrong hediffs. While the MedPod mod is periodically updated with patches for popular third-party mods, it is preferable that mod authors ensure compatibility with MedPod on their end.

## Contents
* [Ignoring or Blacklisting a hediff](#ignoring-or-blacklisting-a-hediff)
* [Whitelisting a hediff](#whitelisting-a-hediff)
* [Greylisting a hediff](#greylisting-a-hediff)
* [Preventing pawns with certain hediffs from using MedPods](#preventing-pawns-with-certain-hediffs-from-using-MedPods)
* [Blacklisting a race](#blacklisting-a-race)
* [Putting it all together](#putting-it-all-together)

## Ignoring or Blacklisting a hediff
If your hediff is not a disease, injury or an otherwise "bad" condition, the simplest way to tell MedPods not to remove it from a pawn during treatment is to use RimWorld's built-in `<isBad>` tag and set it to **`false`**:
```xml
<HediffDef>
    <defName>NotABadHediff</defName>
    <label>Not a bad hediff</label>
    <description>This isn't a bad hediff, so the MedPod shouldn't remove it during treatment.</description>
    <isBad>false</isBad>

    etc...

</HediffDef>
```
If `<isBad>` is not specified, RimWorld will by default assume that your hediff has `<isBad>true</isBad>`, and thus flag it to be removed by MedPods. 

However, if your hediff is supposed to be a "bad" health condition and you still want it to be untreatable, you will need to add the hediff to the MedPod's internal `neverTreatableHediffs` blacklist in your mod's compatibility patch:
```xml
<!-- Example: Prevent MedPod from treating Combat Extended's WearingGasMask hediff -->

<li Class="PatchOperationAdd">
    <xpath>Defs/ThingDef[@Name="MedPodBedBase"]/comps/li[@Class="MedPod.CompProperties_TreatmentRestrictions"]/neverTreatableHediffs</xpath>
    <value>
        <li>WearingGasMask</li>
    </value>
</li>
```
## Whitelisting a hediff
Conversely, you may have an otherwise "good" hediff that you want the MedPod to always treat anyway. You can similarly add the hediff to the MedPod's internal `alwaysTreatableHediffs` blacklist in your mod's compatibility patch:
```xml
<!-- Example: Allow MedPod to treat Combat Extended's Tranquilizer hediff -->

<li Class="PatchOperationAdd">
    <xpath>Defs/ThingDef[@Name="MedPodBedBase"]/comps/li[@Class="MedPod.CompProperties_TreatmentRestrictions"]/alwaysTreatableHediffs</xpath>
    <value>
        <li>Tranquilizer</li>
    </value>
</li>
```
## Greylisting a hediff
You may also have hediffs that should be treated only at a lower priority, so that your pawns don't immediately run to a MedPod unless they also have more urgent injuries - for example, alcohol and drug highs. These can be specified in the MedPod's internal `nonCriticalTreatableHediffs` in your mod's compatibility patch:
```
<li Class="PatchOperationAdd">
    <xpath>Defs/ThingDef[@Name="MedPodBedBase"]/comps/li[@Class="MedPod.CompProperties_TreatmentRestrictions"]/nonCriticalTreatableHediffs</xpath>
    <value>
        <li>AlcoholHigh</li>
        <li>AlcoholTolerance</li>
    </value>
</li>
```
## Preventing pawns with certain hediffs from using MedPods
If you have a hediff that should stop pawns from using MedPods _at all_, you can add the hediff to the MedPod's internal `usageBlockingHediffs` blacklist in your mod's compatibility patch:
```xml
<!-- Example: Prevent pawns from being rescued to MedPods if they are unconscious from Android Tier's Surrogate Remote Control hediff -->

<li Class="PatchOperationAdd">
    <xpath>Defs/ThingDef[@Name="MedPodBedBase"]/comps/li[@Class="MedPod.CompProperties_TreatmentRestrictions"]/usageBlockingHediffs</xpath>
    <value>
        <li>ATPP_InRemoteControlMode</li>
    </value>
</li>
```
## Blacklisting a race
By default, the MedPod can treat all humanoid pawns, including aliens defined using the [Humanoid Alien Races framework](https://steamcommunity.com/workshop/filedetails/?id=839005762).

However, if you have a race that should not use MedPods for technical (e.g. robots, droids, androids) or other (e.g. an primitive tribal alien race that considers advanced technology to be abhorrent to their beliefs) reasons, you can add their race def to the MedPod's internal `disallowedRaces` blacklist in your mod's compatibility patch:
```xml
<!-- Example: Prevent MedPod from treating Androids from Androids Tiers -->
				
<li Class="PatchOperationAdd">
    <xpath>Defs/ThingDef[@Name="MedPodBedBase"]/comps/li[@Class="MedPod.CompProperties_TreatmentRestrictions"]/disallowedRaces</xpath>
    <value>
        <li>Android1Tier</li>
        <li>Android2Tier</li>
        <li>Android3Tier</li>
        <li>Android4Tier</li>
        <li>Android5Tier</li>
    </value>
</li>
```
Pawns from blacklisted races will no longer automatically use MedPods when injured, nor can they be forced to use the MedPod using the right-click float menu.
## Putting it all together
Below is an example of a compatibility patch file for a fictitious mod, which should be placed inside the `Patches` subfolder inside the mod's root directory:
```xml
<?xml version="1.0" encoding="utf-8" ?>

<!-- MedPod Compatibility Patch for MyAwesomeRace, a mod that implements a faction of eccentric high-tech alien space elves -->

<Patch>
    <Operation Class="PatchOperationFindMod">
        <mods>
            <li>MedPod</li>
        </mods>
        <match Class="PatchOperationSequence">
            <operations>

                <!-- Prevent MedPod from treating psychic and non-physiological hediffs -->

                <li Class="PatchOperationAdd">
                    <xpath>Defs/ThingDef[@Name="MedPodBedBase"]/comps/li[@Class="MedPod.CompProperties_TreatmentRestrictions"]/neverTreatableHediffs</xpath>
                    <value>
                        <li>MyAwesomeRace_PsychicHeadache</li>
                        <li>MyAwesomeRace_VomitStickStun</li>
                    </value>
                </li>

                <!-- Allow MedPod to treat Woohoo! powder high -->

                <li Class="PatchOperationAdd">
                    <xpath>Defs/ThingDef[@Name="MedPodBedBase"]/comps/li[@Class="MedPod.CompProperties_TreatmentRestrictions"]/alwaysTreatableHediffs</xpath>
                    <value>
                        <li>MyAwesomeRace_WoohooPowderHigh</li>
                    </value>
                </li>

                <!-- Allow MedPod to treat Whoopee! Whiskey high and tolerance, but only if there are other critical injuries/diseases -->

                <li Class="PatchOperationAdd">
                    <xpath>Defs/ThingDef[@Name="MedPodBedBase"]/comps/li[@Class="MedPod.CompProperties_TreatmentRestrictions"]/nonCriticalTreatableHediffs</xpath>
                    <value>
                        <li>MyAwesomeRace_WhoopeeWhiskeyHigh</li>
                        <li>MyAwesomeRace_WhoopeeWhiskeyTolerance</li>
                    </value>
                </li>

                <!-- Prevent space elves with the hediff from the Sacred Implant of MeNoHeal from ever using MedPods -->

                <li Class="PatchOperationAdd">
                    <xpath>Defs/ThingDef[@Name="MedPodBedBase"]/comps/li[@Class="MedPod.CompProperties_TreatmentRestrictions"]/usageBlockingHediffs</xpath>
                    <value>
                        <li>MyAwesomeRace_HediffDef_MeNoHeal</li>
                    </value>
                </li>
            
                <!-- Prevent MedPod from treating servitor robots for MyAwesomeRace -->
                
                <li Class="PatchOperationAdd">
                    <xpath>Defs/ThingDef[@Name="MedPodBedBase"]/comps/li[@Class="MedPod.CompProperties_TreatmentRestrictions"]/disallowedRaces</xpath>
                    <value>
                        <li>MyAwesomeRace_WorkerBot</li>
                        <li>MyAwesomeRace_SoldierBot</li>
                        <li>MyAwesomeRace_HealerBot</li>
                    </value>
                </li>
                
            </operations>
        </match>
    </Operation>
</Patch>
```