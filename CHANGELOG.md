# Changelog

All notable changes to this project will be documented in this file.

## 2.1.1 - 2026-12-01

### Fixed

- Filament's `TextInput` now validates `string`: the slug generated from the name is a plain string (`Str::slug()` instead of a `Stringable`), and the verify action prefills `subject_id` as a string. Editing records / verifying requests no longer fails validation.

## 2.1.0 - 2026-11-16

- Translations for 17 more languages: ar, az, de, es, fa, fr, hi, it, ja, nl, pl, pt, ru, tr, uk, uz, zh_CN (19 in total with en and pt_BR)

## 2.0.0 - 2026-11-16

Filament panel for [laravel-lgpd-dsar](https://github.com/jeffersongoncalves/laravel-lgpd-dsar): data subject requests (LGPD art. 18).

- Register a request for any of the 9 rights, with the legal deadline
- Verify identity and link the data subject before anything is exported or erased
- Fulfil access/portability (downloadable JSON export) and anonymization/deletion
- Complete manual rights with the response given, or reject with a reason
- Overdue requests flagged, overdue filter, navigation badge with open requests
- English and Brazilian Portuguese (Filament 4)

## [Unreleased]
