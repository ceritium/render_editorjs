# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)

## [Unreleased]

### Security

- Paragraph and List drop link `href`s whose protocol is not http, https, mailto or tel (such as `javascript:`), reported by [mkskovalev](https://github.com/mkskovalev) in [#25](https://github.com/ceritium/render_editorjs/issues/25)

## [0.1.5] - 2024-09-18

### Security

- Ensure render method returns SafeBuffer using safe_join by [mkskovalev](https://github.com/mkskovalev) in [#24](https://github.com/ceritium/render_editorjs/pull/24)

### Added

- This CHANGELOG file itself to track changes.
