---
title: Platform-agnostic React Native core
author:
  - Peter Abbondanzo
  - Cedric van Putten
date: 2026-11-19
---

# RFC1037: Platform-agnostic React Native core

## Summary

A platform that resolves a color differently shouldn't have to replace React Native's graphics library. A platform with different scroll defaults shouldn't have to maintain its own `ScrollView`. Both are hard to do today because shared code makes decisions on behalf of iOS and Android.

**We propose that each library define the parts a platform can supply, with iOS and Android using the same interfaces as everyone else.** Keep shared behavior in React Native. Let a platform reuse an implementation or provide its own from its own repo. Start with one component at a time, including the JS and types we need to prove the interface works. Move the code once we know who owns it.

The existing `react-native` package continues to compose and ship those pieces. We aren't moving iOS or Android out of the monorepo or asking apps to change their imports.

This RFC also writes down how the work gets reviewed and who owns what: on GitHub, with pull requests routed to experts by the CODEOWNERS file we already have, core maintainers accountable for the shared contract and platform maintainers in control of their own implementations. See [Ownership and review](#ownership-and-review).

## Basic example

Suppose your platform has a system color called `accent`. You want to look it up with your SDK, but you don't need a different representation for colors. What should you have to write?

The graphics library already knows how to parse shared inputs. It can ask the host to resolve a platform color through one function. Here's the declaration [proposed for sharing across platforms](https://github.com/react/react-native/pull/61246), in the `facebook::react` namespace:

```cpp
SharedColor parsePlatformColor(
    const ContextContainer &contextContainer,
    int32_t surfaceId,
    const RawValue &value);
```

The platform implements that function in a source file it owns and includes it in its build instead of the stock parser. That's the integration we're proposing. It shouldn't have to copy the declaration, replace `Color` or `Float`, or edit a list of platforms in React Native. The existing Android and iOS builds keep selecting their own parsers.

Run the same consumer with both implementations. A shared numeric color should work in both. A name that only the new host knows should resolve only there. Make its parser return the wrong color and the test should fail even though everything still compiles. That last check tells us more than a successful link does.

Changing the representation of `Color` is a different request. `SharedColor` stores a `Color` by value, so everything that exchanges one has to agree on its layout. A platform can't change that header and keep using a binary compiled against the other definition.

## Motivation

ReactCommon is supposed to be our shared, cross-platform C++, but in practice a lot of platform code lives there too. As of writing, ReactCommon has 82 files under `platform/ios/` folders, 49 under `platform/android/`, and 62 Objective-C++ files. That includes the entire Apple bridgeless host (`RCTHost`, `RCTInstance`) and the Objective-C TurboModule bridge. Outside of ReactCommon, `Libraries/` mixes our JS with 73 Objective-C files and 14 podspecs.

Today we often select a header such as `HostPlatformViewProps.h` by adding a `platform/<os>/` directory to the include path. CMake, podspecs and Buck express that choice differently. If the wrong header happens to compile, we may only find out when a consumer runs. Shared code also checks `ANDROID` and `RN_SERIALIZABLE_STATE` directly. Some of those checks choose behavior. Others affect the shape of a class. We can't safely change them all the same way.

The JS problem isn't confined to `.ios.js` and `.android.js`. An out-of-tree platform can end up copying a shared component to change one conditional inside it, then have to merge unrelated changes every release. The conditional may point to a missing interface, a bug we should fix once, or a useful default we should share. We need to distinguish those before we move the file.

## Detailed design

A host point is the part of a library that a platform can implement. Declare it next to the caller. Document the inputs, result, units, threading and behavior when it's absent, as applicable. Link an existing implementation and the library's own tests. If a platform can use the shared behavior, it shouldn't have to write a forwarding implementation.

**What if the host supplies nothing?** A required operation must have an implementation. Name the missing operation when the build or bundle fails. A host can select a portable implementation if it already does the right thing. For an optional feature, document what the caller observes without it and test that case. An absent implementation isn't permission to silently ignore a required operation.

The shared native target owns portable C++ and interfaces. Platform targets own SDK calls, including Objective-C, Java, Kotlin and JNI. A compiler workaround or an OS portability fix doesn't need to become a React Native platform API. Nor do we need to turn a rollout flag into a permanent requirement for every host.

`ReactCxxPlatform/` remains the test host for Fantom. Shared JS and Fabric tests can run there. Production targets don't depend on it or pick up its implementations as defaults. Running a test on Fantom doesn't exercise a second platform's SDK, package or native implementation.

### Package layout

Here's the layout we're working toward, not a prerequisite for trying the first interface. New workspaces start private. Their contents ship bundled inside `react-native`, not as unpublished npm dependencies. Whether any needs to be published on its own is a [separate decision](#unresolved-questions).

- `packages/`
  - `react-native/`
    - `index.js`, `index.js.flow`, `ReactNativeApi.d.ts` Public JS API + composition
    - `Libraries/`, `src/` Shared components and JS behavior
    - `scripts/react_native_pods.rb` Shim to react-native-ios
    - `ReactCxxPlatform/` Test host for Fantom, stays where it is (see above)
    - `package.json` Bundles core/ios/android into the published package
  - `react-native-core/` Shared C++ interfaces
    - `ReactCommon/` Today's ReactCommon without the `platform/<os>/` dirs
      - `react/**/Host*.h` Each library's host points, next to the code that uses them
    - `portable/` Portable implementations a platform selects by name (today's `platform/cxx`)
    - `cmake/` `react-native-core-config.cmake`
    - `CMakeLists.txt` CMake targets
    - `package.json`
  - `react-native-ios/` iOS implementation and reusable Apple code
    - `hostplatform/` Bindings + iOS implementations of host points
    - `React/`, `ReactApple/` From react-native/ (+ Apple-only code from ReactCommon)
    - `Libraries/` Native iOS modules from `react-native/Libraries/*`
    - `js/` iOS implementations where needed
    - `codegen/` Platform-specific generators, if needed
    - `*.podspec`, `Package.swift`, `third-party-podspecs/`, `scripts/`
    - `package.json`
  - `react-native-android/` Android platform
    - `hostplatform/` Bindings + Android implementations of host points
    - `ReactAndroid/` As today: `src/main/java`, `src/main/jni`, `cmake-utils`
    - `js/` Android implementations where needed
    - `codegen/` Platform-specific generators, if needed
    - `build.gradle.kts`, `settings.gradle.kts`, `gradle/`
    - `package.json`

An out-of-tree platform keeps its own name, repository, build tools and release schedule. It needs to implement only the points it uses and can't reuse. The directories above aren't a required package template.

### What moves where

Shared headers keep their include paths, so `#include <react/renderer/...>` doesn't change anywhere. Only the package root moves.

| Today | Moves to |
| --- | --- |
| `ReactCommon/**` (shared C++) | `react-native-core/ReactCommon/**` |
| `ReactCommon/**/platform/cxx/**` | `react-native-core/portable/**` (selected by name, never a fallback) |
| `ReactCommon/**/platform/ios/**` | `react-native-ios/hostplatform/**` |
| `ReactCommon/**/platform/android/**` | `react-native-android/hostplatform/**` |
| `ReactCommon/react/runtime/platform/ios/**` (`RCTHost`, `RCTInstance`) | `react-native-ios/ReactApple/Runtime/**` |
| `ReactCommon/react/nativemodule/core/platform/ios/**` | `react-native-ios/ReactApple/NativeModule/**` |
| `ReactCommon/react/nativemodule/core/platform/android/**` | `react-native-android/ReactAndroid/src/main/jni/**` |
| `ReactCxxPlatform/` | Stays put as the test host |
| `React/`, `ReactApple/`, native code in `Libraries/*/` | `react-native-ios/` |
| `ReactAndroid/`, Gradle files | `react-native-android/` |

### The host platform interface

Core reaches a platform in three ways.

**Types.** Some platform types sit on hot paths like props parsing and shadow nodes, so they need to stay compile-time. Instead of shadowing ~20 headers through include order, each library declares the types it needs in a small header next to the code that uses them, includes the platform's bindings for just those types, and checks them with C++20 concepts:

```cpp
// react-native-core/.../react/renderer/components/view/HostView.h
#include <react/renderer/components/view/HostViewBindings.h> // provided by the platform

static_assert(std::derived_from<hostplatform::view::ViewProps, BaseViewProps>,
    "view.ViewProps: must derive from BaseViewProps");

// react-native-android/hostplatform/react/renderer/components/view/HostViewBindings.h
namespace facebook::react::hostplatform::view {
using ViewProps = HostPlatformViewProps; // today's Android view props, unchanged
using ViewEventEmitter = HostPlatformViewEventEmitter;
} // namespace facebook::react::hostplatform::view
```

If a platform's `ViewProps` doesn't derive from `BaseViewProps`, or a binding is missing, it fails to compile with a message that names the point. A platform that's happy with core's base types just aliases them, which is effectively what iOS does for view props today. Because each library only includes the bindings it uses, text doesn't pull in image, and a platform that doesn't ship a library doesn't have to bind its points. We'd rather not have one big header that declares everything up front: every library would end up including every other library's points.

**Functions.** A small operation like `parsePlatformColor` needs a declaration and a definition. A missing definition may only show up when an executable links or loads. Run a consumer as well as building the library. [The shared runtime executor declarations](https://github.com/react/react-native/pull/61206) are an example of keeping existing includes working while sharing a declaration.

**Services.** Use an existing service interface when the host owns state, lifetime or a resource, as with an image manager. Don't require startup registration for a constant or a function.

A compile-time check can catch a missing method. It can't tell us whether a channel is in the right units or whether we can call into a UI framework from the current thread. That's what the tests next to the interface are for. Keep existing serialization definitions and type layouts until their consumers can migrate safely. Moving a field into a base class, for instance, can change the type of a pointer to that member even if the layout looks identical.

Changes are additive by default. When a supported interface needs to change, keep the old and new paths working together for a window agreed in review. Explain the supported releases and how to migrate. Source compatibility doesn't promise binary compatibility.

One thing worth calling out: because types are compile-time, core is always built against a platform. There's no platform-independent core binary, but that's true today too.

### Build integration

The builds have to agree on **which code runs**, not on how to describe it. For a given consumer, select one implementation, expose the matching headers and compile definitions, and keep platform-only dependencies out of the shared target. The old build should still work if the app changes nothing.

**Check what ran.** Record the source revision or prebuilt artifact the app used. For the [color example](#basic-example), try a name only the alternate parser recognizes. It should resolve in that build and not in the stock build. Switch back and run the same test again. If the result never changes, a passing build tells us very little.

A build that requests a different implementation must not silently use the stock binary. If the selected headers and binary are incompatible, stop the build and name the conflicting inputs. When switching revisions, make sure the test executable was built from the same inputs as the code under test.

- In CMake, let a platform provide a source or a target when configuring the library. Don't compile the stock parser as well and hope link order picks the right one. A flag on an app can't replace code already compiled into a prebuilt library.
- On Android, check the Gradle build and what an app sees through Prefab in the installed AAR. [Building graphics with the portable `Float.h`](https://github.com/react/react-native/pull/61118) illustrates why the header used to compile the library and the header distributed to consumers are separate checks.
- On Apple platforms, check the source patterns, exported headers and dependencies in the affected CocoaPods and SwiftPM targets. A file can be in one distribution and missing from the other. Keep the podspecs with the sources they need during a move.
- At Meta, Buck can build the same consumer under different configurations and test for a forbidden dependency in the configured graph. That check belongs in that build. A platform maintainer should be able to reproduce the behavior from public sources with their own tools.

### Reusing an implementation

Reuse follows a library or a feature, not a single parent for the whole platform. An Android TV port can reuse Android's native code and share directional focus behavior with tvOS. A port can also implement either behavior from scratch.

On Apple platforms, the package layout above puts `ReactApple/` in `react-native-ios`. That doesn't mean a macOS app should have to build UIKit. Keep reusable Foundation and CoreGraphics code in Apple targets that both platforms can depend on. The Apple maintainers in react/react-native own those targets and review changes with the affected platform maintainers. Each platform owns its UI framework calls and tests.

Consider a Save button that the app disables while a request is in flight. Someone using VoiceOver should be able to tell when the button is unavailable and when they can use it again. iOS and macOS can share the rule for when the button is disabled. UIKit exposes that state through accessibility traits, while AppKit exposes it through the element's enabled state. Test both transitions on each platform.

Use ordinary dependencies and module resolution first. We don't need a platform manifest, a global registry or a new test runner to agree on what one function does. If two tools need the same information and neither can get it from existing inputs, bring that specific example back for review.

### Keeping `react-native` the same

`react-native` bundles core, iOS, and Android when it's published, so they always ship at its exact version and release in lockstep from the monorepo. JS imports don't change. `react_native_pods.rb` becomes a shim that forwards to react-native-ios, the Gradle plugin keeps `reactNativeDir` working, and pod names and Maven coordinates stay the same.

Libraries already refer to `node_modules/react-native/ReactCommon` and `node_modules/react-native/ReactAndroid` in their podspecs and CMake files. Keep those paths working in the published tarball while consumers migrate. Test both a clean install and an upgrade. Don't rely on workspace symlinks to make either build work.

### JS and codegen (Phase 2)

Start in Phase 1 with the JS a component needs to share an implementation. Take `BackHandler`: the order in which listeners run and whether a listener consumed a press can be shared. Where the back press comes from and what happens if nobody handles it belong to the host. [This proposal for sharing the listener logic](https://github.com/react/react-native/pull/61119) illustrates the distinction. Factoring that code out doesn't by itself give an out-of-tree platform a public way to supply the event source.

Metro can resolve a platform-specific module today. The [CLI's out-of-tree resolver](https://github.com/react/react-native/blob/main/packages/community-cli-plugin/src/utils/metroPlatformResolver.js) can also redirect the entire `react-native` package, including subpaths. We'd like a platform to be able to supply just the module it needs. Try that with a real bundle and a documented entry point before introducing a new resolver. A required implementation should fail clearly if it's missing. Use a no-op only where doing nothing is part of the API.

**The bundle doesn't pick the app's types.** A TypeScript project often targets several platforms at once. Keep the existing exports and declaration merging working. Check the Flow source, the generated TypeScript API diff and the legacy declarations. A platform-specific extension belongs with the platform that implements it. It doesn't have to become an optional prop on every app's `View`.

**The types don't pick a native implementation either.** A JS prop can be translated to an existing native value. If it needs a new native prop or event, check the schema, generated code and runtime together. Reuse the generators that produce the right output. Moving Java/JNI or Objective-C++ generators, or opening up discovery to new ones, should solve a demonstrated problem with those outputs.

Doug Lowder's [React Native OOT platform API discussion](https://github.com/react-native-community/discussions-and-proposals/discussions/1009) raises questions about `Platform.OS`, `Platform.Variant` and resolution order. We'd use Phase 2's examples to evaluate those ideas. A TV can reuse Android's native code while sharing a focus API with a TV that doesn't run Android. That doesn't tell us what `Platform.OS` should return, which file Metro should load or which APIs are available. Keep existing `Platform.OS` values working.

**Preserve [`.native` resolution](https://reactnative.dev/docs/platform-specific-code).** This proposal neither deprecates `.native` nor changes resolution precedence. If a library ships `Button.native.js` and `Button.ios.js`, the same `./Button` import should still select `Button.ios.js` on iOS and `Button.native.js` on Android after the package split.

## Ownership and review

React Native is now part of the [React Foundation](https://react.foundation/), and [react/react-native](https://github.com/react/react-native) is its home. This RFC doesn't change governance. It writes down how this particular work gets reviewed and who owns which part, using the processes we already have.

### Review happens on GitHub

Design discussion happens here, and code changes are pull requests against react/react-native, reviewed with GitHub reviews as the [contributing guide](https://reactnative.dev/contributing/managing-pull-requests) describes. Being imported isn't a prerequisite for review: a change is reproduced, discussed, and approved in the open, and then lands through the repository's documented process. A contributor shouldn't need anything beyond public sources to propose, reproduce, or review a change to the boundary.

On pull requests, [CODEOWNERS](https://github.com/react/react-native/blob/main/.github/CODEOWNERS) requests review from the experts it already names. Issues aren't routed that way: they're triaged by hand as the [triage guide](https://reactnative.dev/contributing/triaging-github-issues) describes. For this work, the pull request reviewers are mostly:

| Area | Reviewed by |
| --- | --- |
| Shared C++ in `ReactCommon/` | `@react/native-runtime`, `@react/native-apple`, `@react/native-android` |
| Renderer and Yoga (`ReactCommon/react/renderer/`, `ReactCommon/yoga/`) | `@react/native-renderer` |
| Native modules and bridging | `@react/native-modules-codegen` |
| `ReactCxxPlatform/` and Fantom | `@react/native-testing` |
| `ReactAndroid/` | `@react/native-android` |
| `React/`, `ReactApple/` | `@react/native-apple` |
| Build and release scripts, `sdks/` | `@react/native-build-release` |
| Everything else | `@react/native-maintainers` |

A host point is reviewed by the owners of the library that declares it. CODEOWNERS widens who gets asked for an expert review; it doesn't change who can merge, and core maintainers stay in the loop on every change to the shared contract. When files move into new packages, CODEOWNERS moves with them so the same people keep reviewing the same code. We aren't proposing new teams or new merge rights.

### Who owns what

**Core maintainers are accountable for the shared contract, compatibility, and releases.** They decide what goes into a point, how long an overlap window lasts, and when a change ships.

**Platform maintainers control their implementations.** An out-of-tree platform owns its code and release schedule. It doesn't need core's sign-off to change its implementation, and core doesn't wait on every platform for unrelated work. Changes to iOS and Android still go through review in react/react-native. A small reproduction from public sources is enough to report a problem with the shared code.

### Where to file what

| What you found | Example | Where | Who reviews |
| --- | --- | --- | --- |
| A portability bug in shared code | Shared code assumes a color fits in an integer | An issue or PR on react/react-native, with a failing test | The library's CODEOWNERS |
| An extension request (a new point, or a change to one) | A platform needs to supply its own scroll defaults | A discussion here if it changes the shape of the contract, then a PR that adds the point and its tests and documentation | The library's CODEOWNERS, plus core maintainers for the contract |
| A family implementation (code several platforms share) | Apple helpers used by both iOS and macOS | The repo that owns the family: react/react-native for iOS and Android code, otherwise the out-of-tree repo that hosts it | That family's maintainers |
| A leaf issue (one platform's implementation) | A text measurement bug on Windows | That platform's own repo, like react-native-windows or react-native-macos | That platform's maintainers |

This table says where to file; it isn't automatic routing. Issues still go through manual triage, and only pull requests get reviewers from CODEOWNERS. When it isn't clear which one it is, react/react-native with a reproduction is a fine place to start.

### What a contribution looks like

Say a react-native-windows maintainer finds that shared props parsing assumes a color fits in an integer:

1. They open an issue on react/react-native with a small C++ test or a failing build using a color that isn't an integer. Nobody has to port the problem to iOS or Android first.
2. They send a PR with the test and the fix under `ReactCommon/react/renderer/graphics/`. CODEOWNERS requests review from `@react/native-renderer`, core maintainers see it like any other core change, and CI covers iOS and Android.
3. If the fix needs a new or changed point, the same PR documents it with an example and a regression test. Core maintainers review the contract change.
4. The Windows binding lands in react-native-windows, on Windows' schedule.

[react/react-native#60918](https://github.com/react/react-native/pull/60918) is a useful example of why we shouldn't move files by suffix alone. The shared `ResourceLoader` header and both implementations moved together to `ReactCommon/react/io`. The JNI helper moved to `ReactAndroid`. That kept one target responsible for selecting the implementation, kept `react/io/ResourceLoader.h` working and avoided exporting individual source files across build packages.

Every change toward the boundary should carry the same four things, owned by the upstream owners who review it rather than left to whichever platform hit the problem:

- **Reproduction:** a failing test or build anyone can run from public sources. For #60918, that's a test-host build that shouldn't need anything from Android.
- **Regression:** that test or build stays in CI, so the problem can't quietly come back.
- **Migration:** what downstream has to change, ideally nothing. Private headers like the ones in #60918 need no migration; anything public gets a forwarding path for the overlap window.
- **Rollback:** how to revert the change without reverting unrelated API work or requiring an app change.

### What this doesn't change

No new merge rights, no review SLAs, and no requirement that any out-of-tree platform adopts the interface. Platforms opt in one point at a time, when it helps them.

## Plan of action

We can do two things at once. We can make one component easier to port without moving it, and we can move a library once we know who owns its implementation. Neither should have to wait for the rest of React Native. Each change should leave apps and libraries working as they did before.

### Phase 1: Modularize core

- **Owner:** Cedric van Putten (Expo)
- **Co-owner:** Peter Abbondanzo (Meta)
- **Members:** Expo, Callstack, Platform Expertise working group
- **Size:** M (1–4 person-quarters)
- **Depends on:** Lean Core 2.0 (Stable API), the event loop work (Runtime)

**A platform should be able to change how a component behaves without having to own the component.** It should be able to reuse the JS, type the part it adds and supply the native implementation from its own repo. iOS and Android should use the same interfaces.

#### Start with a component

Take `ScrollView`. What should a platform have to implement to change how quickly a scroll slows down?

```jsx
<ScrollView />
<ScrollView decelerationRate="normal" />
<ScrollView decelerationRate="fast" />
<ScrollView decelerationRate={0.95} />
```

Today [JS translates the two names](https://github.com/react/react-native/blob/main/packages/react-native/Libraries/Components/ScrollView/processDecelerationRate.js) for iOS and Android. When you leave the prop out, [the native props have their own default](https://github.com/react/react-native/blob/main/packages/react-native/ReactCommon/react/renderer/components/scrollview/BaseScrollViewProps.h). Moving just that default out of shared C++ leaves half the decision in JS. Android also [initializes the rate in its own scroll state](https://github.com/react/react-native/blob/main/packages/react-native/ReactAndroid/src/main/java/com/facebook/react/views/scroll/ReactScrollViewHelper.kt). Check the rate the view actually uses, not just the number the component sends.

Try the same component on a third platform with different rates. Leaving the prop out, setting it to `normal` and removing it after an update should all give that host's normal rate. `fast` should use its fast rate. A number should pass through. A platform that offers another preset can type it in its own package and translate it to a number. Apps on other platforms shouldn't see that preset in their types.

What if the OS controls scrolling and doesn't let the app set a rate? The platform can document that the prop has no effect there. Test that setting and clearing it leaves system scrolling alone. That's different from a platform that supports `fast` but silently drops it because the JS helper doesn't recognize the platform.

#### Work in parallel, one library at a time

1. **Share the behavior that doesn't vary.** For `Pressable`, keep the press lifecycle in one place. Android can provide the ripple without other platforms having to implement an Android drawable. Test the same press sequence with and without feedback. A private helper is useful, but until a port can supply the behavior from its own package, we've only shared code inside React Native.
2. **Put the prop on the component that owns its meaning.** [Moving `focusable` into `BaseViewProps`](https://github.com/react/react-native/pull/60865) lets hosts share storage and parsing. It doesn't make every view request focus. Check `tabIndex` precedence, existing `ViewProps` and `ViewPropsAndroid` imports, Flow and both the generated and legacy TypeScript declarations. A TV's preferred focus and directional navigation are separate behaviors.
3. **Let the build pick the implementation.** Start with a function like `parsePlatformColor`. Keep the declaration and caller shared. Build the same consumer with the existing implementation and one that recognizes a color only the new platform knows. A platform changing how it looks up a name shouldn't have to replace the color type. See [Build integration](#build-integration).
4. **Share code within a platform family.** Start with one update in `RCTViewComponentView`. Can iOS and macOS [share the behavior](#reusing-an-implementation) without either one copying the view?

These changes can ship independently. Bring the JS, types and native implementation together on one component, like `ScrollView`, before applying the pattern everywhere.

#### Prove the interface before moving the code

1. **Write down what must stay true.** Put the rule, a working implementation and a test next to the library. If shared code assumes every color fits in an integer, fix that assumption once. Don't ask each platform to work around it. A downstream patch is a clue, not a prerequisite for a new API.
2. **Try another implementation.** Run the same consumer against the stock and alternate implementations. Change the alternate to return the wrong value and show which test fails. Check the missing implementation case too. Once a library supports the point, the next port should change only its own code and build targets. No private imports, edits to `node_modules` or new branches in React Native's build files.
3. **Check the affected builds before the move.** Try the proposed location in a candidate build. Use an unchanged app and native library to check the public headers, types and behavior from the packed JS and installed artifacts, without paths back to a checkout. If a supported build breaks, fix that path before moving the file.
   - On Apple platforms, check SwiftPM target roots and the static and dynamic linkage modes we support in CocoaPods. Splitting out a headers pod can remove a build dependency cycle while leaving the binaries dependent on each other's symbols.
   - On Android, build with Gradle and CMake, then compile and link a consumer using only the headers and library exposed through Prefab in the installed AAR.
   - Check affected Buck targets and supported prebuilt distributions separately. A passing source build doesn't establish what shipped.
4. **Move one implementation.** Once the builds accept either location, move the file in a separate commit. Check that each build compiles exactly one copy, existing imports and includes still work, and reverting just the move restores the old build. Repeat by library, keeping its owners and tests with it. Don't move a portable implementation into the test host.
5. **Compose the packages.** Move shared native code, reusable implementations and platform code into their [respective homes](#package-layout). Keep shipping them together inside `react-native`. Exercise existing library builds, including Expo and Reanimated, before retiring an old path. Publishing the workspaces independently is a separate decision.

**A point is done** when its rule is documented, another implementation runs the same consumer, a deliberately broken one fails for the expected reason and existing iOS and Android users stay compatible. Link the test, the change and the first package that contains it. A working example, a merged PR and a released API answer different questions.

**Phase 1 is done** when the shared native targets no longer own platform SDK implementations, the documented interfaces and package layout ship through `react-native`, and both an independent port and one reusing a family implementation can build from the published inputs without patching core. Start with reference builds we can reproduce from public sources. One successful component doesn't finish the native migration, and a community project doesn't have to switch releases to prove it works.

### Phase 2: Reconcile cross-platform APIs

- **Owner:** Andrew Datsenko (Meta)
- **Co-owner:** Anisha (Amazon)
- **Members:** TBD
- **Size:** M (1–4 person-quarters)

Phase 1 asks whether another platform can implement a behavior. **Phase 2 asks what an app or library can rely on across platforms.** We can start answering that for a component as soon as we have two implementations. We don't need to wait for the last native file to move.

1. **Start with keyboard and focus.** Pick a reference out-of-tree platform and publish examples for focus eligibility, focus requests, keyboard activation, cancellation and disabled controls. Specify which results must agree, which belong to the host, and what happens when a feature isn't supported. Run shared tests where possible and check native interaction on the platform itself.
2. **Compose features across families.** Try directional focus on two TV platforms that don't share a native implementation. Can they share the API and tests without either one importing the other's SDK? Can a host reuse Android's press feedback without opting into TV focus? Keep additions specific to one platform in that platform's package until there's a shared meaning.
3. **Follow an app and a library through the toolchain.** Check actual Metro bundles, public Flow and TypeScript consumers and, for values that cross into native code, the generated specs and native behavior. Test upgrades against the previous supported API. Use those examples to decide which changes to [resolution or Codegen](#js-and-codegen-phase-2) are worth making.

**Phase 2 is done** when a reference port can use the shared components for those interactions, an app and a library pass the public examples and type checks without copying those components, and unsupported behavior is explicit.

**Keep existing imports working.** Bundle the same app for iOS and Android before and after moving a module between packages. An app that imports `BackHandler` from `react-native` should still receive back presses on Android. On iOS, adding and removing a listener should still be a no-op. The app shouldn't need to import a platform package directly.

Try a hoisted install and an isolated pnpm install. Start Metro directly with `NODE_PATH` unset as well as through the app's usual script. A module must resolve from the package that declares the dependency, not by accident from the app root. Keep the app's custom resolver working for unrelated imports and check that an image registered by a library renders in the app using the same asset registry. A port shouldn't have to import React Native's private files, even through an alias.

A change to `Platform.OS` or generator discovery needs its own compatibility plan.

### Phase 3: Platform implementations

- **Owner:** Cedric van Putten (Expo)
- **Co-owner:** Peter Abbondanzo (Meta)
- **Members:** All companies and working groups
- **Size:** L (more than 4 person-quarters)

Phase 3 is where platforms actually adopt the interface and we refine it based on what they hit.

1. **Platforms move onto the interface.** macOS on top of iOS, plus Windows, tvOS, visionOS, Vega, HarmonyOS, and others. Each one stops overriding files in core and stops shipping a copy of our JS.
2. **Share what can be shared.** Where platforms in the same variant can share code (a `TV` implementation for both tvOS and Vega, for example), it moves somewhere they can both depend on it.
3. **Stabilize the interface.** Refine the host points, hooks, props, and components based on adoption until they're well defined, then mark them stable.
4. **Close the compatibility window.** Remove the compatibility folders and core's podspecs.

This is done when out-of-tree platforms no longer override anything in core's tree and the platform APIs are stable.

### How we'll know it's working

We'd rather measure what it's like to maintain a platform than count adoption or pull requests. Those depend on each platform's own priorities, so we track them separately. The ones we care about:

- **Owner routing:** PRs on the boundary get the right CODEOWNERS reviewers, and issues reach the right owners at triage, without being bounced around.
- **Reproduction effort:** can a maintainer demonstrate the problem from public sources with the library's normal tests, a bundle, a failing build or a small app?
- **Self-service integration:** after the initial change to a library, can another platform implement that point with no further edits to React Native? Count any private imports, copied components and manual changes to installed packages.
- **Upgrade cost:** replay a platform upgrade between two named revisions. Record the conflicts, manual edits, patches still carried and time to a running app. Compare like upgrades over the same revisions.
- **Upgrade correctness:** can you upgrade React Native without changing your app and still open the same screens and use the same features? Run the same checks before and after the upgrade, both on the platform sharing an implementation and on the platform adopting it. Track regressions separately from existing bugs and gaps in support for new features.

  Consider a screen with a bordered `View`. In a React Native for Windows upgrade test, the Windows package supplied an older copy of `BaseViewProps.cpp`, the file that reads `View` props. It compiled without warnings, but our native test crashed before it could render the first view because the copy left new prop names unset. Adding the missing names stopped the crash. With `borderInlineWidth: 10`, though, layout reserved 10 points on each side while the renderer received a width of zero. In an app, that would leave a gap where the border should be. Using the updated file from `react-native` fixed both problems. A platform that customizes one prop shouldn't have to maintain the code for every other prop on `View`.

## Drawbacks

Moving a file still makes work for open PRs and forks. Announce each move, keep the old paths working and separate the rename from changes to behavior so it's easy to follow history and revert. There's no single date when every fork has to switch.

An interface we publish becomes something we have to support. A tiny implementation can be cheaper to share as-is than to expose as a new API. Build systems can drift, too. Testing real consumers costs more than checking one list of files, but it catches cases where the right files shipped and the wrong code ran.

## Alternatives

One registry could describe every platform to every tool. It would also ask every platform author to understand our registry before changing one function, and we'd still have to check what each tool shipped. We'd start with the library's own types, tests and build targets. The tradeoff is that we have to document each point where it's used.

A single traits type for all of core would couple otherwise unrelated libraries. A runtime service for every difference would put extra calls and allocations on hot paths. Separate repositories for iOS and Android would make atomic changes harder without solving either problem.

We could also rename `ReactCommon/` while we're at it. We'd rather not combine a move and a rename since it makes rebasing harder for everyone, and renaming inside core later is cheap.

### Prior art

react-native-windows already keeps its Fabric platform files outside core under `Fabric/platform/react/renderer/...`, and this gives that pattern a real interface instead of a shadowed include path. `ReactCxxPlatform/` already separates interfaces (`IHttpClient`, `IImageLoader`) from implementations and powers Fantom. Extracting iOS and Android into their own packages was proposed back in 2019 (#496), and the out-of-tree platforms session at the 2024 Core Contributor Summit landed on reducing core's surface area. More recently, the [React Native OOT platform API](https://github.com/react-native-community/discussions-and-proposals/discussions/1009) discussion started working through `Platform.OS` values, a `Platform.Variant` API, and Metro resolution for out-of-tree platforms, and Phase 2 here builds directly on it.

## Adoption strategy

For app developers, nothing changes. `react-native` keeps its name, its JS API, its pod names, and its Maven coordinates, and it ships the new packages bundled inside it.

Library authors keep using the old paths during the compatibility window. Announce replacements and the supported release range before removing an old path.

Out-of-tree platforms migrate one point at a time, if and when they want to. An implementation can stay on the old interface during the agreed overlap window.

## How we teach this

Start the porting guide with a working implementation, the build target that selects it and the test that fails if you remove it. Show a port that implements the operation and another that reuses it. Link to the owning library, explain which behavior is optional and include the upgrade and rollback steps. A maintainer shouldn't need to read this whole RFC to contribute a parser.

## Unresolved questions

1. Does a workspace need to be published on its own, and if so, should it be unscoped (`react-native-ios`, a peer of `react-native-windows`) or scoped (`@react-native/ios`, like the rest of the monorepo)? Unscoped names also need an npm availability check.
2. Should shared JS stay in `react-native`, or move into core (or its own package) so `react-native` only composes the others?
3. How long do we keep the compatibility folders around: two releases, or until the next major?
4. How long should the overlap window for a changed point be, given that some out-of-tree platforms trail upstream by several releases?
5. Where do Hermes's Apple and Android build pieces in `sdks/` end up?
6. Which Apple implementations can tvOS, visionOS and macOS safely share with iOS, and which require their own SDK or UI framework?
7. Where should JS shared across families live, for example directional focus used by two TV platforms? What public entry point would let either one supply just that behavior?
8. When a portable implementation in `react-native-core/portable/` picks up more than one production user, does it stay there or move somewhere with its own owners?

_File counts are approximate and were taken from `packages/react-native` in November 2026._
