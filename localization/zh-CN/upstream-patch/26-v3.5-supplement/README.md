# OpenYAMM 3.5 supplement (zh-CN). Loads after mm6.po.

Drop `mm6_zz-v3.5.po` into assets_dev/languages/zh-cn/text/.

- `mm6_zz-v3.5.po` (12 entries): the promotion-giver line "Your party has already completed this quest.
  Eligible companions are promoted to <class>." (Global_mm6_mmmerge.lua:318). The Lua builds the sentence by
  appending the class name before it is translated, so the existing msgid (which ends at "promoted to ") never
  matches and the line shows in English. One full-sentence entry per promotion target (12 classes) fixes it
  without touching the engine. A cleaner fix on the engine side: translate "...promoted to {class}." as a
  single format string.

Not verified in-game.
