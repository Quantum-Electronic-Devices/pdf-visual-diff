# Visually compare PDFs

A GitHub Action that compares two directories of PDFs page by page and fails
when they do not look the same. It is meant for regression tests of generated
documents, e.g. to find out whether a change to the LaTeX sources or to the
TeX distribution alters the rendered output.

The comparison is done with [diffpdf](https://pypi.org/project/diffpdf/). Each
page is rendered to an image and compared pixel by pixel. The extracted text is
not compared, so PDFs that look the same but store their text differently pass.

## Usage

```yaml
jobs:
  visual-diff:
    runs-on: ubuntu-latest
    steps:
      # Put the reference PDFs into reference/ and the newly built PDFs into
      # build/ first, e.g. by downloading the artifacts of earlier jobs.

      - name: Compare the PDFs
        id: diff
        uses: Quantum-Electronic-Devices/pdf-visual-diff@<commit-sha> # <version>
        with:
          directory-a: reference
          directory-b: build
          output-directory: visual-diff

      - name: Upload the diff images
        if: ${{ !cancelled() }}
        uses: actions/upload-artifact@<commit-sha> # <version>
        with:
          name: visual-diff
          path: visual-diff
```

The upload step needs the `if:`, because the action fails the job when it finds
a difference, which is exactly when the diff images are needed.

## How it works

1. Every `*.pdf` below `directory-a` is searched for recursively.
2. Each one is compared with the file of the same relative path in
   `directory-b`.
3. For every page that differs, a diff image is written to
   `<output-directory>/<relative path without .pdf>/`.
4. All documents are compared, even after a difference was found. The action
   fails at the end.

| Situation | Annotation | Fails the job |
| --- | --- | --- |
| The documents look the same | – | no |
| Pages differ or the page count differs | warning | yes |
| A document cannot be compared, e.g. a broken PDF | error | yes |
| A PDF exists in `directory-a`, but not in `directory-b` | error | yes |
| A PDF exists in `directory-b`, but not in `directory-a` | warning | no |

## Summary

The action posts a summary to the
[job summary](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands#adding-a-job-summary)
of the workflow run. It contains the number of compared, identical and
different documents, and a table of every document that needs attention with
the reason reported by diffpdf:

> ### ❌ Visual PDF diff failed
>
> Compared 3 PDF pair(s): 1 identical, 2 different, 0 failed to compare; 0 file(s) missing a counterpart.
>
> | Document | Result | Details |
> | --- | --- | --- |
> | manual.pdf | ❌ Different | Page count mismatch: expected 1, got 2 |
> | notes/week1.pdf | ❌ Different | Visual mismatch on pages: 2, 3 |

The same Markdown is written to `<output-directory>/summary.md`. Its path is
available as the `summary-file` output, so a later step can post it somewhere
else, for example as a pull request comment.

## Inputs

| Name | Required | Default | Description |
| --- | --- | --- | --- |
| `directory-a` | yes | | The reference directory. Every PDF in it must have a counterpart in `directory-b`. |
| `directory-b` | yes | | The directory to check. PDFs found only here cause a warning, but no error. |
| `output-directory` | yes | | The directory for the diff images and `summary.md`. It is created if it does not exist. |
| `dpi` | no | `100` | The resolution used to render the pages. Higher values find smaller differences, but take longer. |
| `python-version` | no | `3.15` | The Python version used to run diffpdf. |

## Outputs

| Name | Description |
| --- | --- |
| `summary-file` | Path of the Markdown summary. |
| `compared` | Number of PDF pairs compared. |
| `different` | Number of PDF pairs with visual differences. |
| `errors` | Number of PDF pairs that could not be compared. |
| `missing` | Number of PDFs missing a counterpart in the other directory. |

The outputs are also set when the action fails. Use `if: ${{ !cancelled() }}`
on the steps that read them.

## Requirements

The action is a composite action. It needs a runner with `bash`, sets up Python
with `actions/setup-python` and installs diffpdf with `pip`.

## License

[MIT](LICENSE)
