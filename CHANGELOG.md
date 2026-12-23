# Changelog

## 0.12.1
- Much less work in the background, most of all in raids. With no HoTs up, only pet frames are still checked (for direct heals). A tick repaints the frames showing that player instead of every frame, and spell descriptions are only parsed again when their text changes.
- A HoT shows the moment the cast goes off, not up to 0.1 sec later.
- Sharing: when the game limits addon messages, HoTs wait and go out a moment later with the right time left. Before, they were lost, and other healers never saw them. HoTs go before Bloom amounts. `/hotf debug` shows how many were held back and how many are waiting.
- A tick flash no longer carries on over the next player when a frame switches unit, such as your target.
- HoTs on people you have no frame for are dropped once they run out.
- With the forecast turned off, frames aren't scanned any more.
- The saved cast log only notes units and frames for casts whose target name the game hides (pets in combat), or while `/hotf trace` is on.

## 0.12.0
- Priest Renew. Its text says "Heals the target of 152 damage over 15 sec.", and the word "damage" made HoTForecast skip it as a damage spell. A heal amount written as "<n> damage over" now counts. This affects every rank, and the other classes' HoTs stay the same.
- Bandages read the same way, so channelled spells are now kept out explicitly: anything you channel is never treated as a HoT.

## 0.11.0
- Wild Growth. It ticks every second, and each tick heals a little less than the one before (assumed +6% down to -6% of the average, like the classic spell; Forever doesn't let addons read the real amounts).
- Wild Growth goes on the target's whole party (in a raid, their subgroup), skipping anyone dead, offline or out of sight. In combat the 43-yard range can't be checked, so someone too far away may show it until combat ends, when the real buffs correct it.

## 0.10.1
- HoT bars on EllesmereUI pet frames no longer need a /reload. A pet button that EllesmereUI created before giving it a size got bars with no width, and they were never resized. Every frame's bars are now re-checked against its size each second.
- The cast log also records which frames show the unit a HoT went on, for bug reports.

## 0.10.0
- Druids with Bloom: the heal when Rejuvenation or Regrowth runs out (100% of your Spirit) is added to the HoT's last tick, so the forecast and the tick flash include it.
- Bloom is shared with the group as a separate message. Older HoTForecast versions ignore it and still show the HoT, without Bloom.
- `/hotf debug` shows whether Bloom is known and the Spirit it uses.

## 0.9.4
- HoTs on pets in combat. The game hides the target's name when you cast on a pet in combat, so the HoT was dropped. Now HoTForecast takes the frame under your mouse when you cast (click-casting, mouseover macros), or the pet you have targeted.

## 0.9.3
- The last 10 HoT casts and what the game showed about the target and pets are saved, for bug reports.

## 0.9.2
- `/hotf debug` shows what happened to your last HoT cast, and what HoTForecast can read about your target (name, GUID, buffs).

## 0.9.1
- HoTs cast on pets are tracked. The cast's target was only looked up among players, so pet frames showed direct heals but no HoTs.
- A cast's target is matched against your target, focus and mouseover first, then the group and pets.

## 0.9.0
- HoT bars on every pet frame: EllesmereUI's pet frame, its raid-frame pets (pet header and Beside Owner), and WebbyFrames' party pet minis and raid-style pet tiles. WebbyFrames' main pet frame already had them.
- Direct heals on pets: pet frames without an incoming-heal bar of their own get one from HoTForecast, in green, before the HoT bars. "Direct heals on pets" in the settings turns it off.
- The Pet toggle under Show on is now Pets and covers all of them.

## 0.8.0
- Show HoTs from: Everyone, or Only you. With Only you, other HoTForecast users' HoTs are hidden but still tracked, so switching back shows them straight away. `/hotf show mine|all` does the same from chat.
- "Send your HoTs to the group" now only controls sending. Turning it off no longer hides other users' HoTs; use Show HoTs from for that.

## 0.7.0
- Settings window: `/hotf`, the minimap button, the addon compartment, or Options > AddOns > HoTForecast. Everything the slash commands did is there, plus Test bars and Reset all.
- Show on: switch the bars on or off for party and raid frames, player, target, target of target, focus, focus target and pet. Each covers both EllesmereUI and WebbyFrames.
- EllesmereUI unit frames (player, target, target of target, focus, focus target, pet) show the bars too. If EllesmereUI's own heal prediction is off on a frame, the HoT bars start right at the health edge.
- New icon, also used for the minimap button.

## 0.6.1
- EllesmereUI party frames with Show Self First (or Last) on: your own frame now shows HoTs. It's a separate button that wasn't being picked up.

## 0.6.0
- HoTs are shared between HoTForecast users in your group. Other healers' HoTs join your bars and are timed and flashed like your own. `/hotf share on|off` toggles it, and `/hotf debug` shows what was sent and received.

## 0.5.1
- The tick flash plays on every frame showing that player. Before, it played on only one of them, often not the one you were watching.

## 0.5.0
- WebbyFrames support: player, target, target of target, focus, focus target, pet, party frames and the raid-style party tiles.
- EllesmereUI is no longer required. HoTForecast works with either addon, or both.

## 0.4.3
- The tick flash covers the space the tick heals into. It no longer covers health the target already had, which looked like a health loss.

## 0.4.2
- Ticks follow the real heal more closely. Health regen no longer moves the tick on early.
- The last tick of a HoT flashes too.

## 0.4.1
- `/hotf trace` records tick timing for bug reports.

## 0.4.0
- The next tick waits for the real heal. The health rises into it, then the next tick starts from the new edge.
- A short flash when a tick lands. `/hotf flash` toggles it.

## 0.3.0
- Works with any class's HoTs, read from your spell descriptions.

## 0.2.0
- The next tick is a brighter segment ahead of the rest of the HoT. `/hotf tickalpha` sets its opacity.

## 0.1.0
- First version: a faint bar after the incoming-heal prediction on EllesmereUI raid frames, showing what your HoTs will still heal.
