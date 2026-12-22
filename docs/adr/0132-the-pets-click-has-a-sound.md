# ADR 0126: The pet's click has a sound

- Status: Accepted
- Date: 2026-12-21
- Changes: [0079](0079-the-pet-notifies-and-keeps-quiet.md) (the pet's only sound was the system
  notification's, graded and gated by `pet.sound`; clicking, poking or patting the figure itself
  stayed silent)

## Context

- `pet.sound` (ADR 0079) only rings the system notification for an approval, a question or a
  failed/stalled task. The figure itself gives no audio feedback when the owner directly plays
  with it — clicks it, pokes it quickly or rubs its head (`pet-play.ts`'s `poke`/`pat`/`happy`/
  `pout` reactions, ADR 0087/0109).
- An owner who turns notification sound off (because they do not want every approval to ring)
  should not thereby also lose a playful click sound, and the reverse: an owner who likes the
  click sound may still want quiet system notifications. The two must be independent switches.
- AgentHerd ships 17 figures (ADR 0092 and later), each already carrying its own recorded
  greeting clip (`Figure.voice`, `音效提示词.md`) used for the hello wave. Reusing that same clip
  for the click needs no new assets.

## Decision

1. **A new switch**, `pet.interactionSound`, separate from `pet.notify`/`pet.sound`: on by
   default, the owner's choice, saved and validated exactly like the pet's other boolean
   settings (`packages/host/src/api.ts`, `host.ts`'s `updateSettings`/`petSettings`).
2. **Each figure's own voice line**, not a shared clip: the click plays the same recorded
   greeting (`Figure.voice`) already bundled for that figure's hello wave, so every one of the
   17 figures sounds like itself on a click, poke or pat.
3. **Where it plays**: a direct interaction with the figure itself —
   - a settled click (not a drag) on the full figure or the folded dot (`onFigureClick`,
     `openFromDot`);
   - pressing Enter/Space on the focused figure, the keyboard equivalent of a click;
   - a head-pat gesture recognized by `stepHeadPat` (`pet-play.ts`).

   It does not play while dragging, nor a second time for the same click (the double-click/poke/
   pout reactions that follow a settled click do not play it again).
4. **Quiet hours and snoozes silence it too**: the same `isQuiet` check ADR 0079 already uses for
   notifications also gates the interaction sound, via a small pure helper,
   `playsInteractionSound(settings, now)`, next to `isQuiet` in
   `apps/desktop/src/shared/pet-notify.ts` — pure, so it needs no Electron or DOM to test.
5. **Settings UI**: a row next to 提示音 in 设置 → 桌宠, independent of (not disabled by) the
   system-notification switches.

## Alternatives

- **Reuse `pet.sound`**: the request is explicit that this must be a separate setting; an owner
  silencing approval pings should not also silence a playful click.
- **Play on every `triggerPlay` call, including the ones a click's own double/poke/pout reaction
  fires**: would double the sound on top of the one already played for the settled click that
  led to it; only the settled click/press/pat itself plays it.

## Consequences

- Browsers/Electron can refuse `HTMLAudioElement.play()` outside a user gesture; every call site
  here is inside a click, key-press or pointer-move handler, so this has not been observed, but
  the call is still wrapped in a `.catch(() => {})` so a refusal is silent, not a thrown error.
- An owner on an older host build without `interactionSound` in its saved config gets the
  default (on) the first time `petSettings()` normalizes it, same as any other new pet setting.

## Tests

- `apps/desktop/test/pet-notify.test.ts`: `playsInteractionSound` on/off, quiet hours across
  midnight, and a snooze — mirrors the existing `isQuiet` tests.
- `packages/host/test/host.test.ts`: `interactionSound` defaults to `true`, saves, and is
  rejected when not a boolean.
