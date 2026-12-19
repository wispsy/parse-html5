<table>
  <tr>
    <td valign="middle">
      <img src="https://raw.githubusercontent.com/wispsy/parse-html5/main/docs/assets/parse-html5-avatar.png" width="75" alt="parse-html5 mark" />
    </td>
    <td valign="middle">
      <h1>parse-html5</h1>
      <a href="https://github.com/wispsy/parse-html5/actions/workflows/checks.yaml"><img src="https://img.shields.io/badge/CI%20%F0%9F%8D%91-private-blue" alt="CI 🍑 | private" /></a>
      <a href="https://pypi.org/project/parse-html5/"><img src="https://img.shields.io/pypi/v/parse-html5" alt="pypi | version" /></a>
      <a href="#quickstart"><img src="https://img.shields.io/badge/python-3.14%2B-blue" alt="python | 3.14+" /></a>
    </td>
  </tr>
</table>


Source-preserving HTML5 parsing and safe typed HTML rendering.
Python 3.14+, with no runtime dependencies.

## Quickstart

```sh
python -m pip install parse-html5
```

In a compatible [Evok](https://github.com/wispsy/evok) project, run
`ev add parse-html5` followed by `ev install`.

```python
from parse_html5 import parse, parse_fragment, render

document = parse('<main><h1>Hello &amp; welcome</h1><br></main>')
assert document.children[0].name == "main"
assert document.children[0].source.startswith("<main>")
assert "&amp;" in render(document)  # Text is escaped as needed

fragment = parse_fragment('<p>one</p><p>two</p>')
assert len(fragment.children) == 2
assert render(fragment) == "<p>one</p><p>two</p>"
```

The public AST uses immutable dataclasses for documents, fragments, elements,
text, comments, doctypes, processing instructions and attributes. Each node
can retain its exact source slice and code-point source span. HTML entities
are decoded through the stdlib entity table.

Rendering escapes element text and attribute values by default. It omits
event-handler attributes and unsafe executable URL schemes. The renderer
does not claim to be a full HTML sanitizer; callers that accept untrusted
HTML should apply application-specific policy.

Void elements and raw-text elements are recognized. Optional HTML end tags
receive common correction behavior, including paragraph, list-item, table,
definition-list and option closures.

## Verification

Hosted CI 🍑 is manual. On GitHub dispatch the CI workflow; on GitLab start and
play the manual branch job. To qualify a release, dispatch the release workflow
on the version tag. Upload remains off unless you select the publish input.

Locally, use CPython 3.14 in an isolated environment:

```sh
python -m pip install --require-hashes --only-binary=:all: -r .ci/bootstrap.txt
python scripts/verify.py
python scripts/check_distribution.py --output-dir dist
```
