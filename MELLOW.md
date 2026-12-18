# Mellow research and Tide implementation plan

Reviewed 19 November 2026. The confirmed reference is Mellow by Sunshine Club, the self-care app with a cloud companion.

## Public interface reviewed

| Screen | What the published UI shows | Adaptation for Tide |
| --- | --- | --- |
| Home | A companion in a landscape above a mood summary and three short activities. Each activity has its own completion state. | Put a ray in a tide pool. Reflect the latest daily check-in in the water and count completed activities once each. [Home screenshot](https://mellowapp.in/assets/Simulator%20Screenshot%20-%20iPhone%2017%20Pro%20-%202026-06-06%20at%2016.21.53.png) |
| Daily rituals | A picker groups activities into categories and distinguishes available choices from selected ones. | Let people choose three from Tide's check-in, breathing, journaling, listening, and reset flows. [Ritual picker screenshot](https://mellowapp.in/assets/Simulator%20Screenshot%20-%20iPhone%2017%20Pro%20-%202026-06-06%20at%2016.23.02.png) |
| Shelter | A list of short activities opens individual experiences, including a five-senses exercise and tactile play. | Add a guided sensory check and a pool where a tap makes ripples. [Shelter screenshot](https://mellowapp.in/assets/Simulator%20Screenshot%20-%20iPhone%2017%20Pro%20-%202026-06-06%20at%2016.22.26.png) |

Mellow also describes prompts, affirmations, a focus timer, puzzles, virtual currency, world customization, and social features. Tide's existing product brief emphasizes private, offline student practice and excludes social feeds, AI counseling, and subscriptions. This implementation focuses on daily rituals and short individual activities. [Mellow product tour](https://mellowapp.in/) · [Developer's App Store listing](https://apps.apple.com/in/app/mellow-self-care-calm/id6759960297) · [Tide product brief](../resources/PRD.md)

## Implementation plan

1. Build the Home illustration in Flutter with original artwork, bundled typefaces, and Tide's inner-weather labels. Keep the one-minute reset immediately available.
2. Save the chosen routine in the current profile on this device. Derive daily completion from dated activity records so existing history, repeated actions, and skipped ratings behave consistently.
3. Add a short prompted journal entry, five-senses grounding, tactile ripple play, a focus timer, and affirmation cards. Reuse the existing journal history and breathing, listening, and reset flows. Provide English and Hindi labels, accessible controls, and a reduced-motion presentation.
4. Exercise the normal routes from Home, check selection persistence and date boundaries, and run the Flutter analyzer, test suite, and web build.

## Implemented design

The Home screen now pairs the tide pool with the one-minute reset and editable routine. The design document includes a rendered screen, the visual rationale, each activity's completion rule, and the states of the new tools. [Tide pool design](../design-system/tide/TIDE_POOL.md)

## Verification

Flutter analysis passed and all 49 tests passed. Coverage includes local-day rollover, routine persistence, journal retrieval and erasure, focus timing, and Hindi tool screens at 320 logical pixels with 200% text. A debug Android APK and a standard JavaScript web build compiled successfully. The web compiler flagged the existing secure-storage dependency during its optional WebAssembly compatibility check.
