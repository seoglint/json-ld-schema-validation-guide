# JSON-LD schema validation guide

A short checklist to validate JSON-LD schema markup and fix schema markup errors before a page goes live. It works with any schema markup validator or structured data validator.

## 1. Check that it is valid JSON

- Use double quotes for every key and string.
- Put a comma between properties and none after the last one.
- Quote every property name.

## 2. Check the schema basics

- `@context` is `https://schema.org`.
- `@type` is a real Schema.org type. A misspelling such as `Artical` is not a JSON error, so a syntax check will not catch it.
- The properties for that type are present, for example `name` on an Organization or `mainEntity` on a FAQPage.

## 3. Check the page, not only the code

The markup should describe content that visitors can see on the page.

## 4. Test in more than one place

Valid JSON, meaningful Schema.org markup and Google rich-result eligibility are three different checks. Use a JSON-LD validator or schema checker and, if you want a Google feature, Google's Rich Results Test.

## Example: a trailing comma

Invalid, because JSON does not allow a comma after the last property:

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Example Co",
  "url": "https://www.example.com",
}
```

Fixed:

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Example Co",
  "url": "https://www.example.com"
}
```

## Tools and write-ups

- [Free schema markup validator (SEOGlint)](https://www.seoglint.com/schema-markup-validator.html), runs in the browser
- [How to fix JSON-LD schema errors: 12 mistakes tested](https://www.seoglint.com/blog/json-ld-schema-errors-tested.html)
- [Free schema markup generator (JSON-LD)](https://www.seoglint.com/schema-generator.html)

*I built SEOGlint. The write-up above covers observations from that one tool and does not test Google's Rich Results Test.*
