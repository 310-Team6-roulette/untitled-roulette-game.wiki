This page documents a focused refactor of the triggered effects system, which primarily resides in `RunState`, to improve the maintainability and structure of the existing codebase. The content covers how the lifecycle events, which were originally represented as string-based values, were converted to a dedicated `EffectType` enum and how future development can take advantage of this refactor.

## What Was Changed
Previously, string values such as “roundStart” and “beforeSpin” were used to define lifecycle events. These strings were used in numerous different classes, including `RunState`, `Card`, `RoundManager`, and `GameScreen`. This was refactored to use a dedicated `EffectType` enum:
```
public enum EffectType {
    ROUND_START,
    BEFORE_SPIN,
    AFTER_SPIN,
    ROUND_END,
    CHARM_CONSUMED,    
}
```
In addition to this change, methods such as `RunState.triggerEffects()` and all other relevant lifecycle methods were updated to accept this `EffectType` instead of `String`. Example:
```
runState.triggerEffects(EffectType.ROUND_START);
```
This structural change was intentionally kept focused on the triggered effects system. All existing effect behaviour, as well as the general codebase behaviour, was preserved while the underlying implementation was made more maintainable.

## Maintainability and Technical Debt
TBD