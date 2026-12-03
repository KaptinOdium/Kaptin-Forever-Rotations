# Collection 2026.12.03

Hunter 1.0.13 adds melee Disengage with a living pet and optional out-of-combat Aspect of the Cheetah for all three specializations. Update the three Hunter profiles, reload them in Simia and bind the learned spells. See the [Hunter settings](classes.md#hunter) or [download the Hunter update](https://github.com/KaptinOdium/Kaptin-Forever-Rotations/raw/refs/heads/main/downloads/Kaptin-Forever-Hunter-1.0.13-Update.zip).

Hunter 1.0.12 fixes repeated switches between Aspect of the Monkey and Aspect of the Hawk after learning Cheetah. All three Hunter profiles recognize learned and active ranks of the preferred combat aspect. To update from 1.0.11, replace the three Hunter YAMLs and reload the rotation list. Your existing bindings and companion 1.0.3 work with this update.

Restoration Druid 2.3.17 adds a group Rejuvenation cast specifically to prepare Swiftmend. This works independently of the routine Rejuvenation slider. In a battleground, choose Raid focus binds and check the two spells with `/khanbindings swiftmend`. The update has offline coverage. For a live check, keep an enemy selected and confirm both heals land on the intended teammate in the combat log. See the [Druid class guide](classes.md#druid).

Hunter 1.0.11 adds **Targeting > Keep pet stance on breakable CC (Follow)** for Beast Mastery, Marksmanship and Survival. The option defaults off and uses the **Auto Shot @retarget_stop** binding from companion 1.0.3. Update the three Hunter profiles and reload the rotation list. See the [Hunter setup](classes.md#hunter).

Enhancement Shaman 1.0.7 adds Deac's optional Clearcasting priority for Chain Lightning in engaged packs. See [Shaman setup](classes.md#shaman) to enable it.

KhanForeverBindings 1.1.7 adds `/khanbindings swiftmend` for Restoration Druids. It compares Swiftmend's saved binding and macro with the working Rejuvenation focus route. See the [Druid binding check](classes.md#druid) for an in-game test.

Hunter 1.0.10 adds pull-time estimates for Bestial Wrath and Rapid Fire across all three specializations. With the default 18-second minimum, a dying target in a long pull can qualify for cooldowns. A short pull holds cooldowns even when the selected target has more time left. Unknown pull time falls back to target lifetime, and a selected boss always passes the time check. Turn off **Cooldowns > Use remaining pull time for Bestial Wrath and Rapid Fire** for target-only timing. With companion 1.0.3 installed, update the three Hunter profiles and reload the rotation list.

Hunter 1.0.9 updated Beast Mastery, Marksmanship and Survival for fights against selected enemy players in battlegrounds. Pet Attack and Auto Shot startup retries leave room for the regular shot rotation.

Restoration Druid 2.3.16 checks ranked Rejuvenation and Regrowth auras on the injured member. When the spell-wide usability flag rejects Swiftmend, the profile can try an eligible party or raid member with your HoT, within range and at or below your Swiftmend threshold. Verify the recipient in the in-game combat log. See the [Druid class guide](classes.md#druid) for bindings.

Restoration Shaman 1.0.6 has independent group healing, group cures, weapon imbue and air totem settings. Review these four choices once after updating. Choose Party under Focus binds and run AutoBind to heal dungeon allies while an enemy stays selected. The [Shaman binding guide](shaman-bindings.md) also describes direct party bindings.

Druid Cat, Bear and Manual Feral 2.3.20 update Bear damage and Lacerate refreshes. Cat now follows a manual switch to Bear even with automatic form entry enabled. Cat and Bear also preserve Travel and Aquatic Form during automatic buffs and caster support.

Added Arcane, Fire and Frost Mage leveling profiles. See the [Mage leveling guide](mage-leveling.md) for the simulated builds and results.

Standalone Cat 2.3.19 adds an optional out-of-combat Faerie Fire pull, off by default. Auto Prowl takes priority while you approach in Cat Form, including outside the configured Prowl distance and while waiting for the stealth aura.

Enhancement 1.0.5 can drop Searing with AoE off for a lone engaged enemy and replace an individual totem that has fallen out of range. Setup is under Shaman in [class features](classes.md). Totemic Recall stays under player control.

Standalone Cat can now heal you in combat after you manually leave animal form. Enable this option to keep control of combat form changes. With Loot Nearby enabled, Cat can also use Interact when WoW clears your target and reports a nearby lootable corpse. See the Druid setup in [class features](classes.md).

The Cat tester reports Shred is working again. The cause of the earlier positional rejection remains unknown.

## Included updates

- Paladin 2.7.4 / 2.5.7 / 2.3.18: Ret/Prot recognize every trained preferred-aura rank and preserve an active preferred aura even if the named spell lookup fails. The earlier rank-aware self-blessing fix is retained. This does not diagnose native key delivery or change dispels.
- Standalone Cat 2.3.18 adds combat self-healing in caster form and nearby corpse interaction. Cat and manual Feral 2.3.14 also support adjustable Auto Prowl, exclusive Pounce/Ravage openers and War Stomp interrupts.
- Hunter 1.0.8, companion 1.0.3: ordinary retargeting no longer shares the protective Passive macro; new `@retarget_stop` binding required for optional retargeting.
- Shaman 1.0.4, companion 1.0.0: air-slot checks use reported active occupants, avoiding an unavailable legacy name's false absence flag. Active utility totems remain protected. Enhancement Windfury-first priority, weapon imbues, shields, Fire Nova and healing reserves remain. Reload the YAML; no new binding or addon update is required. Existing Air slot choices still apply.
- Warlock 1.3.3: engaged-mouseover DoTs and optional own-pet engagement support, retaining health/mana recovery.
- Warrior 1.0.2: Fury stance recovery allows a configurable 15-rage loss by default; normal attacks spend higher rage down while Bloodrage waits. Whirlwind covers its full 8-yard radius, and both offensive self-buffs require an engaged melee enemy. Position/AoE safeguards remain. Blood Fury and curse-only Shatter Curse support is retained. Ordinary stance/racial keys are required; companion 1.0.0 is unchanged. 63 offline Warrior scenarios passed; the reported live stance cause and actual casting still need confirmation.
- Paladin and Druid use shared companion 1.1.7. Warlock uses companion 1.3.3.

## Compatibility and known issues

These target WoW Forever interface **16001** and the inspected Simia host APIs. Hunter/Shaman/Warrior integration was checked against **12.176**. This is not a compatibility guarantee for every future loader update. The optional Warlock pet patch supports **12.175 only**. The older Hunter group installer and experimental Warlock ground installer are excluded from this normal collection.

The Protection report where Judgement requests appear but no cast follows a target switch is still under investigation. A manual key worked in the reported case; the cause and fix are not established.

Existing source test reports have known gaps: two Paladin scenarios (other-tank/mouseover-taunt handling and Echo/cooldown/spare-mana coverage) and three broader Druid settings-coverage checks were already failing before these latest fixes. Packaging does not resolve or conceal those results.

Offline profile/scenario and companion checks cover conditions and generated macros, not native input delivery, live threat/focus visibility, pet AI or measured DPS. Hunter dungeon entry was confirmed by a tester; new retarget pet behavior still needs live verification. Shaman Chain Heal bounce geometry is not modeled. Party/raid healing depends on correctly configured native bindings and routing. Restricted combat information can leave an action ineligible.

## Package verification

The collection builder parses all 23 YAML files, rejects duplicate keys and validates profile expressions. It verifies declared versions, TOC dependencies, source files and ZIP integrity. `manifest.json` records portable file hashes and profile versions. Run `python tools/verify_package.py` to check the extracted files.
