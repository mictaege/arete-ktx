# Changelog

## 2026.12

- Count consecutive same-type steps for the Given/When/Then/And prefix (matches Java seq/step semantics)
- Do not duplicate the display name into the annotation desc

## 2026.11

- Add `delimiter` parameter to `ref(...)` DSL for full `<project><delimiter><value>` ref labels

## 2026.10

- Fix cross-family dependency versions: reference shared version via project.version instead of hardcoded literals (2026.9 POMs pointed at 2026.8)

# Changelog

## 2026.9

- Add JUnit extension support to Kotlin DSL (`extendWith`/`registerExtension`)
- Add JUnit lifecycle hooks to Kotlin DSL (`beforeAll`/`beforeEach`/`afterEach`/`afterAll`, `afterVariant`)
- Add `project` parameter to `ref()` DSL (`Ref#project` parity)
- Propagate `@Tag` annotations to test descriptors in arete-ktx engine
- Fix Kotlin DSL example parameter handling
