# click-docs-gen

Utilities for automatically documenting [Click] applications.

!!For click internal use only!!

[Click]: https://click.palletsprojects.com/

## Sphinx directives

`click_docs_gen.sphinx` adds two directives, adapted from [click-extra]:
`click:source` (alias `click:example`) defines and shows a Click CLI, and
`click:run` runs it at build time and shows the output as a terminal session.

```python
# conf.py
extensions = ["click_docs_gen.sphinx"]
click_docs_gen_enable_exec_directives = True
```

```rst
.. click:source::

   import click

   @click.command
   @click.option("--name", default="World")
   def hello(name):
       click.echo(f"Hello, {name}!")

.. click:run::

   result = invoke(hello, args=["--name", "Alice"])
   assert result.output == "Hello, Alice!\n"
```

````myst
```{click:source}
import click

@click.command
@click.option("--name", default="World")
def hello(name):
    click.echo(f"Hello, {name}!")
```

```{click:run}
result = invoke(hello, args=["--name", "Alice"])
assert result.output == "Hello, Alice!\n"
```
````

Both directives run arbitrary Python with the privileges of the Sphinx
build, so they stay disabled until `conf.py` opts in. A failing assertion
aborts the build.

### Options

| Option | Description | Default |
| --- | --- | --- |
| `:show-source:` / `:hide-source:` | Show or hide the directive's Python source block. | Shown on `click:source`, hidden on `click:run` |
| `:show-results:` / `:hide-results:` | Show or hide the rendered execution output. | Hidden on `click:source`, shown on `click:run` |
| `:show-prompt:` / `:hide-prompt:` | Show or hide the `$` prompt line before command output. | Shown |
| `:language:` | Override the Pygments lexer (or pass as the directive argument). | `python` (`click:source`), `shell-session` (`click:run`) |
| `:emphasize-result-lines:` | Highlight lines in the results block (like `:emphasize-lines:` for source). | None |

All Sphinx [code-block] options (such as `:linenos:`, `:caption:`, and
`:emphasize-lines:`) are also supported and forwarded to the rendered blocks.
`:lineno-start: 0` starts numbering at zero. `:dedent: 0` preserves
indentation, while `:dedent:` without a value removes common indentation.

[click-extra]: https://github.com/kdeldycke/click-extra
[code-block]: https://www.sphinx-doc.org/en/master/usage/restructuredtext/directives.html#directive-code-block

## Development

This project uses [uv] and the same tooling as [pallets/click].

```
uv sync
uv run pre-commit install --install-hooks
uv run tox run          # tests, style, typing
uv run tox run -e typing
```

This project is not published to PyPI.

[uv]: https://docs.astral.sh/uv/
[pallets/click]: https://github.com/pallets/click
