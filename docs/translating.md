# Translating Casad

## Current status

The shared internationalization registry and embedded locale catalogs exist
for the six required languages. The server resolves request language from
`?lang=`, the `lang` cookie, `Accept-Language`, and the configured default,
serves `/locales/{lang}.json`, and renders the integrated page shell with the
selected `lang` and text direction. The CLI and agent send
`Accept-Language` on requests. The preferences pages, shared navigation and
footer, homepage and About labels, health-section labels, privacy controls, and
shared error messages use the locale catalogs. Other page content, API
responses, JavaScript, command output, prompts, and help text remain mostly
English, so the catalogs and language preference do not yet mean the
application is fully translated.

## Required locale set

AI.md requires at least these languages in every binary:

| Code | Language | Direction | Required plural categories |
|------|----------|-----------|----------------------------|
| `en` | English | LTR | `one`, `other` |
| `es` | Spanish | LTR | `one`, `other` |
| `fr` | French | LTR | `one`, `other` |
| `de` | German | LTR | `one`, `other` |
| `it` | Italian | LTR | `one`, `many`, `other` |
| `ar` | Arabic | RTL | `zero`, `one`, `two`, `few`, `many`, `other` |

These six catalogs are embedded in the server, CLI, and agent. Their metadata,
key parity, and language-resolution behavior have tests. Run the project test
gate to verify the catalogs; a passing locale-parity check does not establish
that every user-visible string has been translated.

## Translation workflow

English (`en.json`) is the source for message keys and text. For a new
language, add `src/common/i18n/locales/{lang}.json`, translate every value,
fill in its metadata, and add the language to the shared registry. For an
existing language, update that language's locale file only. Keep the
registry, embedded catalogs, configuration behavior, and language selector
in sync.

Locale files use UTF-8 JSON with two-space indentation, no comments or trailing
commas, and the same structure, key order, and message keys as `en.json`. Do
not translate or rename keys. Preserve each named `{placeholder}` exactly;
only its position in a sentence may change. Use complete, natural sentences,
one consistent register, and the CLDR plural categories required for the
language. A plural message is one parity key; each locale supplies the
categories its language requires, always including `other`.

Keep product and brand names, protocol and technology names, code, file names,
configuration keys, URLs, literal user-entered values, `operationId` values,
and license-mandated attribution text unchanged. Do not translate `llms.txt`
headings or route summaries. The glossary below records the source meanings;
locale metadata carries each language's agreed native name and direction.

## Terminology glossary

| Source term | Meaning in Casad |
|-------------|------------------|
| domain | The managed identity and policy boundary, not a generic application organization |
| token | A credential used to authenticate an API request; never display or log a secret after issuance |
| scope | The bounded set of operations and resources a credential or delegated role may access |
| rotate | Replace a credential or key and retire the previous value according to its lifecycle |
| revoke | Invalidate a credential or grant before its normal expiry |
| node | A server participating in a Casad deployment or cluster |

## Review and credits

AI may provide a best-effort translation when it can produce natural wording;
human translators can correct it at any time. Do not ship guessed translations
for a language where wording cannot be reviewed reliably. Review translated
pages at 320, 768, and 1280 pixels; check right-to-left layouts mirrored, and
confirm long text does not clip or overflow. Add translator names or handles to
the locale file's `meta.translators` and update this page's credits when the
translation is merged. The current catalogs have no translator credits yet.
