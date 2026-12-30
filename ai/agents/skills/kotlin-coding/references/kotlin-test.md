# Kotlin Testing Guidelines

## Kotest assertions

When using Kotest, prefer the most specific matcher that directly expresses the intended check.
Choose matchers available in the project's Kotest version and dependencies. Do not add a dependency
solely to obtain a more specific matcher.

- Prefer a matcher on the original subject over extracting a property or evaluating a predicate
  solely for an assertion. This takes precedence over Boolean matchers such as `users.isEmpty().shouldBeTrue()`.
- Use `shouldBeTrue()` or `shouldBeFalse()` when the Boolean result itself is under test.
- Keep `shouldBe` for direct equality checks such as `actualUser shouldBe expectedUser`.

| Avoid | Prefer |
|---|---|
| `users.size shouldBe 1` | `users.shouldBeSingleton()` |
| `users.size shouldBe 3` | `users.shouldHaveSize(3)` |
| `users.isEmpty() shouldBe true` | `users.shouldBeEmpty()` |
| `users.contains(user) shouldBe true` | `users.shouldContain(user)` |
| `map.containsKey(key) shouldBe true` | `map.shouldContainKey(key)` |
| `(count > 0) shouldBe true` | `count.shouldBeGreaterThan(0)` |
| `enabled shouldBe true` | `enabled.shouldBeTrue()` |
| `enabled shouldBe false` | `enabled.shouldBeFalse()` |
| `result shouldBe null` | `result.shouldBeNull()` |

Preserve ordering, multiplicity, nullability, and equality semantics when changing assertions.
For example, replacing `ids shouldBe listOf(12)` with `ids.shouldBeSingleton()` would lose the value check.
