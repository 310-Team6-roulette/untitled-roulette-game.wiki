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
Because the original string-based implementation had to be duplicated throughout the codebase, it introduced technical debt. Not only that, any string could be passed to effect methods, so a typo such as:
```
triggerEffects("roundstart");
```
would only be detectable at runtime, as it would compile successfully.

By changing this to an `EffectType` enum, the events become part of the program's type system, so invalid effect types are detected at compile time. Additionally, the event definitions are centralised, reducing the risk of accidental typos or inconsistent names across the codebase.

These changes also improve code documentation, navigation, and refactoring. While a `String` does not provide any indication of what a valid event type is, `EffectType` clearly communicates what the defined lifecycle events are. In addition, because these events are defined, IDEs can locate instances of these specific effect types, making it easier to identify when and where an event is triggered and handled. This makes modifying any effects safer, as references to a specific enum value can be updated without manually searching through arbitrary string literals.


## Future Changes
TBD