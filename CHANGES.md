## Version 0.1.0

Unreleased

- Preserve explicit zero values for code-block options such as
  `lineno-start` and `dedent` in the Click directives.
  [#3](https://github.com/Rowlando13/click-docs-gen/issues/3)
- Initial project setup.
- Add the `click_docs_gen.sphinx` extension with the `click:source` and
  `click:run` directives, adapted from click-extra. `click:example` is an
  alias of `click:source`.
- Require Click >= 8.2 and Sphinx >= 9.
