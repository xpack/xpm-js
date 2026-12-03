# Multi-entry templates: design specification

Status: proposal, not implemented (2026-09-23).

## 1. Purpose and scope

A new template form lets one matrix generate several related actions or
build configurations. The generated entries keep the template's position
among its siblings, and the template is marked explicitly with a
`template:` key prefix.

Today each template generates exactly one entry per matrix combination.
Related entries that share a matrix, such as the `-debug` and `-release`
build configurations, need one template each, with the matrix and the
derived expressions copied into every one of them.

The change affects:

- `@xpack/xpm-lib`: parsing, detection, and expansion of templates
  (`Actions`, `BuildConfigurations`, `TemplateExpander`), and property
  layering.
- `xpm` (this repository): the code that lists actions and configurations
  (`src/xpm/run-action.js`), error reporting, and the tests.
- `website/docs/`: user documentation for actions, build configurations,
  and templates; `CHANGELOG.md` in both packages.

Out of scope: changes to the Liquid engine, to the matrix value syntax
(for example `join_lines`), and to non-template actions and build
configurations.

## 2. Current design

A key is a template when its name contains Liquid syntax. The template has
a `matrix` and a `template` property, and generates one entry per
combination. The references below are to the compiled `@xpack/xpm-lib`
(`node_modules/@xpack/xpm-lib/dist/`).

| Aspect | Current behaviour | Where |
| --- | --- | --- |
| Detection | `hasLiquidSyntax(name)` on the key; `isHidden()` also tests `includes('{{')` | `classes/actions.js` and `classes/build-configurations.js`, `initialise()`; `BuildConfigurations.isHidden()` |
| Content | `matrix` (object, required) and `template` (string or array for actions, object for build configurations) | `Actions._expandTemplateActions()`, `BuildConfigurations._processTemplate()` |
| Expansion | The key is expanded once per combination, then an `instanceFactory` creates the entry | `classes/template-expander.js` |
| Combination order | The first matrix key varies slowest, the last one fastest | `classes/combinations-generator.js` |
| Limit | At most 420 combinations per template (`COMBINATIONS_GENERATOR_MAX_COMBINATIONS_LIMIT`) | `classes/combinations-generator.js` |
| Name order | Regular names reserve their slot in `_actionsMap` during `initialise()`; generated names are inserted at the template's position; `names` returns the map keys, so the order is the declaration order | `Actions.initialise()` |
| Duplicates | A generated name already present raises `duplicate action name "..." could not be generated from template.` | `Actions._processTemplate()` |
| Run-time matrix | Each generated action stores its combination and exposes it as `matrix` during substitution | `Action` constructor, `matrixParameters` |

Property substitution is done in a single step:

1. The top-level `xpack.properties` form the base map
   (`classes/data-model.js`).
2. A build configuration merges its own and inherited `properties` over the
   base, so the later layer wins (`classes/build-configurations.js`).
3. `performSubstitutions()` wraps the merged map in a
   `LiquidPropertiesDrop`. When a property value that contains `{{` or `{%`
   is read, `liquidMethodMissing()` renders it against the same context.
   References between properties therefore resolve late, against the final
   merged map.

Consequence: a layer cannot extend the value it overrides.
`"x": "{{ properties.x }}-suffix"` refers to itself after the merge.

## 3. Proposed syntax

A template is an entry whose key starts with `template:`, placed among
the regular entries of `actions` or `buildConfigurations`, at the position
where its generated entries must appear.

```text
"template: <label>": {
  "matrix":     { <dimension>: [ <values> ], ... },   // required
  "properties": { <name>: <value>, ... },             // optional
  "actions":    { <name pattern>: <action>, ... }     // in actions sections
  "buildConfigurations": { <name pattern>: <configuration>, ... }
                                          // in buildConfigurations sections
}
```

### 3.1 Key and label

- The prefix is exactly `template:` (lower case, no space before the
  colon).
- The label is the rest of the key, with leading and trailing whitespace
  removed. It must not be empty.
- The label is not parsed and is used only by readers and in error
  messages. It is never an action name or a configuration name.
- Recommended style: the name pattern of the generated entries, with
  `<...>` for the parts that vary, and `{a,b}` for alternatives, for example
  `template: qemu-aarch64-<variant>-cmake-gcc<version>-{debug,release}`.
  This makes a duplicate label likely to mean a real collision of
  generated names (see 4.6).

### 3.2 Members

| Member | Required | Content |
| --- | --- | --- |
| `matrix` | yes | Same as today: an object whose values are arrays of strings; the order of the keys is significant (4.2) |
| `properties` | no | An object; a template layer of properties (4.3) |
| `actions` | yes, in an `actions` section | An object of name pattern → action (a string or an array of strings, as for regular actions) |
| `buildConfigurations` | yes, in a `buildConfigurations` section | An object of name pattern → build configuration (the same content as a regular build configuration, including `hidden`, `inherits`, `properties`, `actions`, `dependencies`, and `devDependencies`) |

No other members are allowed. The inner collection must match the section
that holds the template and must not be empty.

Name patterns and the content of the entries may use `{{ matrix.* }}`,
`{{ properties.* }}` (including the template's own properties), and the
other substitution variables available today.

### 3.3 Example: actions

```json
"template: test-qemu-aarch64-<variant>-<builder>-gcc<version>": {
  "matrix": {
    "qemu-aarch64-variant": [
      "{{ properties.qemu-aarch64-variants | join_lines }}"
    ],
    "builder": [
      "{{ properties.builders | join_lines }}"
    ],
    "aarch64-none-elf-gcc-version": [
      "",
      "{{ properties.aarch64-none-elf-gcc-versions | join_lines }}"
    ]
  },
  "properties": {
    "config": "qemu-aarch64-{{ matrix.qemu-aarch64-variant }}-{{ matrix.builder }}-gcc{{ matrix.aarch64-none-elf-gcc-version }}"
  },
  "actions": {
    "test-{{ properties.config }}": [
      "{% assign config = properties.config %}{{ properties.actions-setup-build-test-for-config }}"
    ],
    "clean-{{ properties.config }}": [
      "rm -rf build/{{ properties.config }}"
    ]
  }
}
```

### 3.4 Example: build configurations

This replaces the two templates
`qemu-aarch64-{{ ... }}-cmake-gcc{{ ... }}-debug` and `...-release` in
`tmp/tests/template/package.json`.

```json
"template: qemu-aarch64-<variant>-cmake-gcc<version>-{debug,release}": {
  "matrix": {
    "qemu-aarch64-variant": [
      "{{ properties.qemu-aarch64-variants | join_lines }}"
    ],
    "aarch64-none-elf-gcc-version": [
      "",
      "{{ properties.aarch64-none-elf-gcc-versions | join_lines }}"
    ]
  },
  "properties": {
    "baseName": "qemu-aarch64-{{ matrix.qemu-aarch64-variant }}-cmake-gcc{{ matrix.aarch64-none-elf-gcc-version }}",
    "baseShortName": "q{{ matrix.qemu-aarch64-variant }}cg{{ matrix.aarch64-none-elf-gcc-version }}"
  },
  "buildConfigurations": {
    "{{ properties.baseName }}-debug": {
      "inherits": [
        "qemu-aarch64-{{ matrix.qemu-aarch64-variant }}-cmake-gcc",
        "cross-aarch64-none-elf-gcc-dependencies"
      ],
      "properties": {
        "shortConfigurationName": "{{ properties.baseShortName }}d"
      }
    },
    "{{ properties.baseName }}-release": {
      "inherits": [
        "{{ properties.baseName }}-debug"
      ],
      "properties": {
        "buildType": "MinSizeRel",
        "shortConfigurationName": "{{ properties.baseShortName }}r"
      }
    }
  }
}
```

## 4. Semantics

### 4.1 Detection

Each key of an `actions` or `buildConfigurations` object is classified, in
this order:

1. It starts with exactly `template:` → a template in the new form.
2. It looks like a misspelt prefix (matches `/^\s*template\s*:/i` but not
   rule 1) → configuration error.
3. `hasLiquidSyntax(key)` → a template in the current (legacy) form.
4. Otherwise → a regular entry.

A key in the new form whose label contains `{{` or `{%` is an error, so
that a key never carries both markers.

Keys that start with `template:` are reserved. `xpm run "template: ..."`
and `--config "template: ..."` fail with an error that says the name is a
template label, not an action or configuration.

### 4.2 Expansion order

The generated entries replace the template at its position among its
siblings. Inside the template, the order is combination-major:

```text
for each combination (first matrix key slowest, last key fastest):
  for each entry, in the order it is declared:
    emit the entry, with its name expanded
```

This keeps related entries (for example `-debug` and `-release` for one
combination) next to each other. The order of the matrix keys is
therefore significant and must be documented.

Note: merging several legacy templates into one template changes the
order of the output (legacy templates are, in effect, pattern-major). This
only happens when a package is edited to the new form, so compatibility
is not affected.

### 4.3 Properties layering

The template's `properties` form one more layer in the existing
single-step merge. The later layer wins:

| Context | Layers, lowest to highest precedence |
| --- | --- |
| Top-level action from a template | top-level → template |
| Build-configuration action from a template | top-level → build configuration (with inherited) → template |
| Build configuration from a template | top-level → template → entry's own `properties` (then inheritance, as today) |

Rules:

- Nothing is evaluated during the merge; references are resolved late,
  against the final map, as today (section 2). A template property that
  uses `{{ properties.x }}` sees the final value of `x`, including an
  override in the entry.
- Declaration order inside `properties` does not matter.
- A layer cannot extend the value it overrides (section 2).
- Template properties are visible at run time, not only during expansion:
  - Build configurations: the simplest implementation merges them into
    each generated configuration's `properties`, beneath the entry's own
    values, before the configuration object is created. They are then
    inherited like any other property by configurations that inherit a
    generated one.
  - Actions: each generated action stores the template properties next to
    its `matrixParameters`, and they are overlaid on the properties map
    when the action body is substituted.
- Name patterns are expanded with the top-level properties (and, for
  build-configuration actions, the configuration properties), the template
  properties, and `matrix`. The entry's own properties are not available
  for its name.

### 4.4 Matrix

The `matrix` syntax and processing (`processMatrixForExpansion()`) are
unchanged, including the empty string used as a value, and the expansion
of `join_lines` values.

### 4.5 Limits

The limit of 420 applies to the number of combinations, not to the number
of generated entries (combinations × entries).

### 4.6 Uniqueness and duplicates

- A generated name must not be the same as another generated name (in the
  same template or another one) or a regular name in the same collection.
- A name pattern that does not depend on every matrix dimension produces
  duplicates, and is reported by the same check.
- Duplicate JSON keys (including two templates with the same label) cannot
  be detected after `JSON.parse()`, which silently keeps the last one. The
  recommended label style (3.1) reduces the risk; detection needs a
  duplicate-aware JSON parser (8.1).

### 4.7 Hidden build configurations

`hidden` is set per generated entry, as for regular configurations. The
`isHidden()` implementation must stop testing `includes('{{')` on the
original key, and must use recorded metadata instead (5.1).

## 5. Validation and error messages

All messages must name the template by its label and, where applicable,
the entry pattern and the combination.

| Condition | Message (suggested) |
| --- | --- |
| Misspelt prefix | `key "Template: x" looks like a template; use the exact prefix "template:"` |
| Empty label | `template has an empty label (key "template:")` |
| Label with Liquid | `template label "x" must not contain Liquid syntax` |
| Value not an object | `template "x" must be an object` |
| Missing or invalid `matrix` | `template "x" has no matrix` / `matrix is not an object` |
| Missing inner collection | `template "x" in actions must have an "actions" object` |
| Wrong inner collection | `template "x" in buildConfigurations must not have "actions"; use "buildConfigurations"` |
| Empty inner collection | `template "x" generates no entries` |
| Unknown member | `template "x" has unknown member "y"` |
| `properties` not an object | `template "x" properties must be an object` |
| Legacy member in new form | `template "x" uses "template"; in the new form use "actions" or "buildConfigurations"` |
| Invalid entry content | the existing message for regular entries, followed by `in entry "pattern" of template "x"` |
| Duplicate generated name | `duplicate action name "n" generated by entry "pattern" of template "x" for matrix {k: v, ...}` |
| Too many combinations | the existing message, followed by `in template "x"` |
| Name of a label used as an action or configuration | `"template: x" is a template label, not an action` |

### 5.1 Metadata to keep per generated entry

To produce these messages, and to replace the `includes('{{')` test,
record for each generated name: the template key, the entry pattern, and
the combination. The existing `_jsonActionsNamesMap` (generated name →
JSON key) can be extended, or replaced by a map to a small record.

## 6. Compatibility and migration

- The legacy form (Liquid in the key and a `template` member) continues to
  work unchanged.
- Deprecating the legacy form, if wanted, is done later through
  `XpmPolicies`, keyed on `minimumXpmRequired`: packages that require the
  new xpm version get a warning for the legacy form.
- Older xpm versions do not recognise the new form: a `template: ...` key
  has no Liquid syntax, so it is treated as a regular action or
  configuration with invalid content. Packages that use the new form must
  set `minimumXpmRequired` to the first version that supports it, and the
  documentation must say so.

### 6.1 Migration of `tmp/tests/template/package.json`

| Current templates | New form |
| --- | --- |
| `native-{{ builder }}-gcc{{ version }}-debug` and `-release` | One template, 2 entries, matrix `builder`, `native-gcc-version` |
| `native-{{ builder }}-clang{{ version }}-debug` and `-release` | One template, 2 entries |
| `qemu-<arch>-{{ variant }}-cmake-gcc` and `-meson-gcc` (hidden bases), for cortex, aarch32, aarch64, riscv | One template per architecture, 2 entries, matrix `variant` |
| `qemu-<arch>-{{ variant }}-{cmake,meson}-gcc{{ version }}-{debug,release}` | One template per architecture, 4 entries, matrix `variant`, `version`; the `shortConfigurationName` stem moves into template properties |
| `*-gcc{{ version }}-dependencies`, `*-clang{{ version }}-dependencies` | One entry each; converting is optional |
| `test-*` action templates | Each has a different matrix and body, so they stay separate templates; converting to the new form is optional |

The 28 native and QEMU build configuration templates become 10 (2 for
native, and 2 per architecture); the 5 dependency templates are not
affected.

## 7. Implementation plan

### 7.1 `@xpack/xpm-lib`

1. Add a key classifier (for example `classifyTemplateKey(key)` returning
   `regular`, `legacy`, or `template`, with the label), and the prefix
   constant. Use it in `Actions.initialise()` and
   `BuildConfigurations.initialise()`.
2. Add a validation function for the new form (members, types, inner
   collection matching the section).
3. Extend `TemplateExpander` with a method that expands several entry
   patterns per combination, in combination-major order, with the
   template properties added to the substitution variables used for the
   names.
4. `Actions`: insert the generated names at the template's position (as
   the legacy path does), record the metadata (5.1), and pass the template
   properties to each `Action`.
5. `Action`: store the template properties and overlay them on the
   properties map when substituting the action body.
6. `BuildConfigurations`: merge the template properties into each
   generated configuration's `properties` (beneath the entry's own values)
   before the configuration is created; record the metadata; change
   `isHidden()` to use it.
7. Reject the use of a `template:` name in `get()` and `has()` with the
   message from section 5.
8. Update the error messages (section 5).

### 7.2 `xpm` (this repository)

1. Update `@xpack/xpm-lib`.
2. Review `src/xpm/run-action.js` (listing of actions and
   configurations, lookup of `args[0]`), and `src/xpm/link.js`, for
   assumptions about template keys.
3. Add fixtures under `tests/mock/` and a TAP test for `xpm run` with the
   new form (listing order, running a generated action, a generated build
   configuration, and the errors).

### 7.3 Tests (`@xpack/xpm-lib`)

- Classification of keys, including misspelt prefixes and empty labels.
- Order: combination-major, entries in declaration order, and the
  position among regular siblings.
- Properties layering for the three contexts in 4.3, including an entry
  that overrides a template property and a template property that refers
  to an overridden one.
- Run-time visibility of template properties in action bodies and in
  build-configuration actions.
- `inherits` between entries of the same combination, in both directions.
- Duplicate detection: within a template, between templates, and against
  regular names; a pattern that ignores a matrix dimension.
- Combination limit with several entries.
- Legacy form unchanged.

### 7.4 Documentation

- `website/docs/`: a section on templates with both forms, the ordering
  rule, the properties layering, the label convention, and the
  `minimumXpmRequired` requirement.
- `CHANGELOG.md` entries in both packages.

## 8. Open questions

### 8.1 To decide or verify

- Self-referencing properties: what happens with
  `"x": "{{ properties.x }}"`? `LiquidPropertiesDrop` renders the value
  against the same context, and the outer iteration limit
  (`PERFORM_SUBSTITUTION_MAX_ITERATIONS`) does not cover this recursion.
  The Liquid engine may detect it; this has not been tested. If it
  recurses without a clear error, track the keys being resolved in the
  drop and report `circular reference to "properties.x"`. This is an
  existing issue, but template properties make it more likely.
- Duplicate JSON keys: whether to read `package.json` with a parser that
  reports duplicate keys. It would also catch duplicate regular names.
- The first xpm version that supports the new form, and whether and when
  to deprecate the legacy form.
- Whether `xpm run` should later accept a template label and run all its
  generated actions. Not part of this proposal.

### 8.2 Alternatives considered and rejected

| Alternative | Reason for rejection |
| --- | --- |
| Plain label without a prefix | Indistinguishable from a regular name, for readers and for the parser |
| Detection by the shape of the value | Regular build configurations are also objects |
| Separate sections (`actionTemplates`, `buildConfigurationTemplates`) | Cannot keep templates next to related regular entries; the order matters |
| A separate `variables` member | `properties` already has a layering model that users know; one concept instead of two |
| Pattern-major order | Splits related entries such as `-debug` and `-release` |
