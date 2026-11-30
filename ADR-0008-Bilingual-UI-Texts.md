# ADR 0008 - Bilingual user interface (German and English)

Status: Accepted (owner request, 2026-11-30)

## Context

The owner asked for German and English texts, using the "enum pattern" of the other projects.
The pages and the menu of ph-oton itself (administration, login, change password) already come in both languages and are not touched.

## Decision

* Every text lives in an enum of the package `com.helger.phorm.uploader.text` that implements `IHasDisplayTextWithArgs`, is annotated `@Translatable` and creates its texts with `TextHelper.create_DE_EN (de, en)`.
* One enum per page or service area (`ECommonText`, `ELayoutText`, `EValidateText`, ...), so that the enums stay small.
* Languages: `de_DE` and `en_GB` are registered, the default is `en_GB`.
  The user switches with the language drop down in the header (one entry per locale registered in the ph-oton locale manager, linked with `getLinkToMenuItem (Locale, String)`), or with the request parameter `locale`; the choice is remembered for the session.
* Pages resolve texts with the display locale of the request (`aWPEC.getDisplayLocale ()`).
  The page name (and thereby the menu entry and the title) is passed as an enum constant to `AbstractAppWebPage`.
* Messages of the services (the reason why something was refused, the outcome of an upload) are `LocalizedMessage` objects: a text enum constant plus arguments, or `LocalizedMessage.plain (...)` for texts of other libraries and exceptions, which are shown as they are.
  The page resolves them with the display locale of the user.
  `getMessage ()` of a result keeps returning the English text, which is what the log and the audit trail contain.
* Findings of the ph-scuba content checks (the "details" below a result) come from the libraries and stay English.

## Rules for writing texts

* Texts with arguments use the `MessageFormat` syntax: `{0}`, `{1}` and **single quotes are doubled** (`''`).
  Texts without arguments are used as they are, so a single quote stays single there.
* Arguments are passed as strings, so that numbers are not formatted with a grouping and nothing is boxed: `Integer.toString (n)`, `Long.toString (n)`.
  `LocalizedMessage.of` refuses everything but a string or another `LocalizedMessage`.
* A CLI command inside a sentence is passed as `{0}` and shown as code with `AbstractAppWebPage.divWithCode`.
* The test `TextEnumsTest` checks every enum of the package: both languages exist, both use the same placeholders, and no placeholder is lost by a quote that is not doubled.

## Scope

All pages of this application (upload, validate, the wizards, VES status, browse, repositories, phorm status, start page, menu, header), and the messages of the services behind them.
