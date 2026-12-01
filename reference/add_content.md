# Attach native ellmer content to a prompt

Attach documents, PDFs, uploaded-file references, or other native ellmer
Content objects. Requires an ellmer-backed provider. Ellmer handles
upload lifecycle and provider-specific content support. Content is
attached to the first request and retained in native history during
feedback and retries.

## Usage

``` r
add_content(prompt, content)
```

## Arguments

- prompt:

  A string or a
  [`tidyprompt()`](https://kennispunttwente.github.io/tidyprompt/reference/tidyprompt.md)
  object.

- content:

  An ellmer Content object or a nonempty list of Content objects.

## Value

A
[`tidyprompt()`](https://kennispunttwente.github.io/tidyprompt/reference/tidyprompt.md)
with an attachment
[`prompt_wrap()`](https://kennispunttwente.github.io/tidyprompt/reference/prompt_wrap.md).

## See also

[`add_image()`](https://kennispunttwente.github.io/tidyprompt/reference/add_image.md)

## Examples

``` r
if (requireNamespace("ellmer", quietly = TRUE)) {
  notes <- ellmer::ContentText(text = "The meeting starts at 10 a.m.")
  add_content("Summarize these notes.", notes)
}
#> <tidyprompt>
#> The base prompt is modified by a prompt wrap, resulting in:
#> > Summarize these notes. 
#> Use 'x$base_prompt' to show the base prompt text.
#> Use 'x$construct_prompt_text()' to get the full prompt text.
#> Use 'get_prompt_wraps(x)' to show the prompt wraps.
#> 
```
