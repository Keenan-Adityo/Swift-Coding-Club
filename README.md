# Swift Coding Club

A monorepo of exercise projects from Apple's [Swift Coding Club meeting plans](https://developer.apple.com/learn/swift-coding-club/meeting-plans/#app-design).

The meeting plans take a club "from idea to app." There are six topics, and each one pairs tutorials from [Develop in Swift](https://developer.apple.com/tutorials/develop-in-swift/) with numbered meetings. Before each meeting you do a tutorial on your own. At the meeting you do a group activity that extends it. This repo holds the code and notes from both.

> New to Xcode, Swift, or SwiftUI? Start with the **SwiftUI** topic. Apple recommends its tutorials as the entry point.

## Requirements

- A Mac with the latest [Xcode](https://developer.apple.com/xcode/). SwiftUI previews mean you don't need a physical device, and that includes Apple Vision Pro for the spatial computing topic.
- [SF Symbols](https://developer.apple.com/sf-symbols/) for icons in the design and UI exercises.
- Create ML (part of Xcode) and Reality Composer Pro for some later topics.

## Repository layout

```
Swift-Coding-Club/
├── 01-app-design/
├── 02-swiftui/
├── 03-data-modeling/
├── 04-app-development/
├── 05-machine-learning-and-ai/
└── 06-spatial-computing/
```

Each topic folder contains one folder per chapter. Chapter folders hold:

- the Xcode project built in that chapter's tutorial
- the projects from its club meetings (for example `MyselfInSixWords/` or `AddressLabel/`)
- a `NOTES.md` file with answers to "Reflect on the concepts" and the "Extend your app" ideas you tried

Naming convention: `NN-topic/NN-chapter/ProjectName/`, for example `02-swiftui/01-explore-xcode/MyselfInSixWords/`.

## Topics

| # | Topic | Tutorials | Meetings | Start here |
|---|-------|-----------|----------|------------|
| 1 | [App design](#1-app-design) | 6 | 10 | [Welcome to App Design](https://developer.apple.com/tutorials/develop-in-swift/welcome-to-app-design) |
| 2 | [SwiftUI](#2-swiftui) | 5 | 10 | [Welcome to SwiftUI](https://developer.apple.com/tutorials/develop-in-swift/welcome-to-swiftui) |
| 3 | [Data modeling](#3-data-modeling) | 7 | 9 | [Welcome to Data Modeling](https://developer.apple.com/tutorials/develop-in-swift/welcome-to-data-modeling) |
| 4 | [App development](#4-app-development) | 5 | 8 | [Welcome to App Development](https://developer.apple.com/tutorials/develop-in-swift/welcome-to-app-development) |
| 5 | [Machine learning and AI](#5-machine-learning-and-ai) | 6 | 12 | [Welcome to Machine Learning and AI](https://developer.apple.com/tutorials/develop-in-swift/welcome-to-machine-learning-and-ai) |
| 6 | [Spatial computing](#6-spatial-computing) | 3 | 6 | [Welcome to Spatial Computing](https://developer.apple.com/tutorials/develop-in-swift/welcome-to-spatial-computing) |

Each checklist below gives the **prep** (done on your own before the meeting) and the **club** activity (done together). Tick items off as you go.

---

### 1. App design

`01-app-design/`: discover, prototype, test, and iterate on an app idea.

**Ch 1: Discovery.** Ask questions, listen to users, define features.
- [ ] **M1.** Prep: *Explore the app design cycle*, *Ask questions*. Club: interview each other about your app ideas in pairs or threes.
- [ ] **M2.** Prep: *Organize your features*. Club: walk through sketches or a screen list and define what each screen does.
- [ ] **M3.** Prep: *Discovery conclusion*, "Reflect on the design principles." Club: discuss what makes favorite apps work (purpose, focus, emotional impact).

**Ch 2: Prototypes.** Build an interactive prototype that feels like a real iOS app.
- [ ] **M4.** Prep: *Build an interactive prototype*. Club: a partner tries one essential feature while you note where they hesitate.
- [ ] **M5.** Prep: *Prototypes conclusion*, "Use high-fidelity resources." Club: explore [SF Symbols and the design resources](https://developer.apple.com/design/resources/#tools).

**Ch 3: Testing and validation.** Watch people use the prototype to make it clearer.
- [ ] **M6.** Prep: *Test your app*. Club: run tests in threes (one person builds, one tests, one takes notes).
- [ ] **M7.** Prep: *Validate your app*. Club: share and discuss what the tests turned up.
- [ ] **M8.** Prep: *Testing and validation conclusion*. Club: review the [HIG on layout](https://developer.apple.com/design/human-interface-guidelines/layout).

**Ch 4: Iteration.** Revisit and strengthen the design.
- [ ] **M9.** Prep: *Iterate on your design*. Club: build a color palette (primary, accent, neutral base).
- [ ] **M10.** Prep: *Iteration conclusion*. Club: decide whether the design is ready to build.

### 2. SwiftUI

`02-swiftui/`: Xcode, views, layout, state, and lists.

**Ch 1: Explore Xcode.**
- [ ] **M1.** Prep: *Hello, SwiftUI* (a messaging-app prototype). Club: two "Extend your app" ideas.
- [ ] **M2.** Club: `MyselfInSixWords` uses six `Text` views with padding and backgrounds, arranged in `HStack` and `VStack` combinations.

**Ch 2: Views, structures, and properties.**
- [ ] **M3.** Prep: *Customize views with properties* (a weather forecast). Club: one or two extensions.
- [ ] **M4.** Club: add a computed color that changes when `high > 80`, applied with `.foregroundStyle`.

**Ch 3: Layout and style.**
- [ ] **M5.** Prep: *Design an interface* (onboarding screens). Club: add a third onboarding page.
- [ ] **M6.** Club: build a swipeable book with `.tabViewStyle(.page)`.

**Ch 4: Buttons and state.**
- [ ] **M7.** Prep: *Update the UI with state* (a dice roller). Club: make the dice itself tappable.
- [ ] **M8.** Club: design and build an app with one or two buttons.

**Ch 5: Lists and text fields.**
- [ ] **M9.** Prep: *Create dynamic content*. Club: one extension.
- [ ] **M10.** Club: `AddressLabel` turns `@State` text fields into a formatted address.

### 3. Data modeling

`03-data-modeling/`: custom types, Swift Testing, SwiftData, and Observation.

**Ch 1: Custom types and Swift Testing.** A game-score model.
- [ ] **M1.** Prep: *Model data with custom types*. Club: one extension.
- [ ] **M2.** Prep: *Add functionality with Swift Testing*. Club: add a winning-point total, set in settings, with tests.

**Ch 2: Models and persistence.** A birthday list saved with SwiftData.
- [ ] **M3.** Prep: *Save data*. Club: each member picks one extension.
- [ ] **M4.** Club: replace `names: [String]` in Pick-a-Pal with SwiftData `Pal` models.

**Ch 3: Navigation, editing, and relationships.** Friends and favorite movies.
- [ ] **M5.** Prep: *Navigate sample data*. Club: move sample data into a `SampleData` class.
- [ ] **M6.** Prep: *Create, update, and delete data*. Club: create a SwiftData iOS app from the template and study its code.
- [ ] **M7.** Prep: *Work with relationships*. Club: one or two extensions.

**Ch 4: Observation and shareable data models.** An alphabet game.
- [ ] **M8.** Prep: *Complete a game with logic*. Club: one or both extensions.
- [ ] **M9.** Club: add difficulty modes.

### 4. App development

`04-app-development/`: the Grateful Moments app, with custom layouts, badges, accessibility, and localization.

**Ch 1: Views and data storage.**
- [ ] **M1.** Prep: *Swift fundamentals*, *Collect, model, and store data*. Club: support multiple images per entry.
- [ ] **M2.** Prep: *Use a custom layout view*. Club: add cases to `HexagonLayout`.
- [ ] **M3.** Club: swap the hexagon SF Symbol for another shape.

**Ch 2: User experience features.**
- [ ] **M4.** Prep: *Create an algorithm for badges*. Club: one or both extensions.
- [ ] **M5.** Club: show up to two accessories plus a count in `HexagonAccessoryView`.

**Ch 3: App refinement.**
- [ ] **M6.** Prep: *Add inclusive features*. Club: test on different preview devices and screen sizes.
- [ ] **M7.** Prep: *Investigate and fix a bug*. Club: write unit tests for `unlockBadges`.
- [ ] **M8.** Club: localize Grateful Moments, following [Localizing Landmarks](https://developer.apple.com/documentation/xcode/localizing-landmarks).

### 5. Machine learning and AI

`05-machine-learning-and-ai/`: Natural Language, Vision, Create ML, Core ML, Image Playground, and Foundation Models.

**Ch 1: Natural language.** Sentiment analysis of hiking opinions.
- [ ] **M1.** Prep: *Analyze sentiment in text*. Club: return the detected language from `Scorer`.
- [ ] **M2.** Club: expand `Sentiment` from three cases to five, each with an SF Symbol.

**Ch 2: Recognize text in images.** Vision and Translation.
- [ ] **M3.** Prep: *Extract text from images*. Club: cropped images, a speed/accuracy setting, and bounding boxes colored by confidence.
- [ ] **M4.** Club: choose among multiple Vision candidates.

**Ch 3: Model training with Create ML.** Predict trail difficulty.
- [ ] **M5.** Prep: *Train a Core ML model*. Club: tune linear regression parameters.
- [ ] **M6.** Club: work out the risk formula from `TrailData1k.csv`, then train a model for a new target.

**Ch 4: Custom models with Core ML.**
- [ ] **M7.** Prep: *Custom models with Core ML*. Club: adjust risk categories and display the exact risk.
- [ ] **M8.** Club: update the risk live with `.onChange` instead of using a Submit button.

**Ch 5: Image generation with Image Playground.**
- [ ] **M9.** Prep: *Utilize image generation features*. Club: let users supply an initial image concept.
- [ ] **M10.** Club: generate and display multiple variations with `ImageCreator`'s `limit`.

**Ch 6: Intelligent features with Foundation Models.** A quiz app.
- [ ] **M11.** Prep: *Generate structured content*. Club: one or both extensions.
- [ ] **M12.** Club: add and display a `score` property.

### 6. Spatial computing

`06-spatial-computing/`: visionOS windows, ornaments, and volumes.

**Ch 1: Windows in visionOS.**
- [ ] **M1.** Prep: *Add depth to your app*. Club: two extensions.
- [ ] **M2.** Club: `CloserWordGrid` is a layout built with `Grid` and `GridRow`.

**Ch 2: Ornaments and multiple windows.**
- [ ] **M3.** Prep: *Present common controls in an ornament*. Club: one or both extensions.
- [ ] **M4.** Club: a `List` that uses `openWindow` to bring a window forward.

**Ch 3: Volumes in visionOS.** 3D content with Reality Composer Pro.
- [ ] **M5.** Prep: *Create 3D models in the Shared Space*. Club: one or both extensions.
- [ ] **M6.** Club: study the [Hello World](https://developer.apple.com/documentation/visionos/world/) sample's scenes and volumetric window style.

---

## Resources

- [Swift Coding Club](https://developer.apple.com/learn/swift-coding-club/)
- [Develop in Swift tutorials](https://developer.apple.com/tutorials/develop-in-swift/)
- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- [Apple Design Resources](https://developer.apple.com/design/resources/)

## License

Tutorial starter code and sample projects belong to Apple and are subject to its license terms. Original club work in this repo is for learning purposes.
