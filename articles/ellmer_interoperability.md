# Working with ellmer

You can use an ellmer chat directly with
[`tidyprompt::send_prompt()`](https://kennispunttwente.github.io/tidyprompt/reference/send_prompt.md).
Set up the provider and model in ellmer, then use tidyprompt when your R
code needs a reply in a particular form. For example, you might need a
number for a calculation or named fields for a table.

## Send a prompt

If you’ve already configured an ellmer chat, pass it to
[`send_prompt()`](https://kennispunttwente.github.io/tidyprompt/reference/send_prompt.md).
The example below uses OpenAI. To run it, install ellmer and set
`OPENAI_API_KEY` in your R environment.

``` r

library(tidyprompt)

chat <- ellmer::chat_openai(model = "gpt-4.1-mini")
question <- "What is 5 + 5?"
send_prompt(question, chat)
```

## Get a value you can use in R

A plain prompt returns text. Add
[`answer_as_integer()`](https://kennispunttwente.github.io/tidyprompt/reference/answer_as_integer.md)
when you need a number you can calculate with. It checks for a whole
number and asks the model to try again if the reply doesn’t fit.

``` r

number <- question |>
  answer_as_integer() |>
  send_prompt(chat)

number + 1
```

For several fields, use a schema to name what you want back. A date and
a city are easier to put into columns when each has its own field. With
a model that supports structured output, the following call returns an R
list with `date` and `city`.

``` r

note <- "The workshop is in Utrecht on 12 May 2026."
fields <- ellmer::type_object(
  date = ellmer::type_string(),
  city = ellmer::type_string()
)
instruction <- "Extract the city and the date in YYYY-MM-DD format."

paste(instruction, note) |>
  answer_as_json(schema = fields, type = "ellmer") |>
  send_prompt(chat)
```

## Give the model a file to read

If your notes are already saved in a file, pass the file with the
prompt. This example reads `notes.txt` from your working directory.

``` r

file <- ellmer::content_document_file("notes.txt")
add_content("Summarize these notes in two sentences.", file) |>
  send_prompt(chat)
```

File support depends on your ellmer provider. Tidyprompt keeps the
attachment available if it asks the model to try again.

## Use a tool before asking for fields

An ellmer tool lets the model call an R function for information, for
example when the data you need lives in a database. Ellmer turns off
tool calls during native structured output, so get the information first
and then ask for the fields in a second call.

``` r

read_note <- ellmer::tool(
  function() note,
  "Read the workshop note.",
  name = "read_note"
)

lookup <- "Read the workshop note and tell me what it says." |>
  answer_using_tools(tools = read_note, type = "ellmer") |>
  send_prompt(chat, return_mode = "full", max_requests = 5)
```

With ellmer 0.5.0 or later, `max_requests = 5` caps the lookup at five
model requests. That includes follow-ups after a tool call and attempts
after feedback. See
[`?limit_requests`](https://kennispunttwente.github.io/tidyprompt/reference/limit_requests.md)
if you want to set a limit on a prompt you reuse.

The second call takes the saved conversation so the model can use the
note it already read.

``` r

add_msg_to_chat_history(lookup$chat_history, instruction, role = "user") |>
  answer_as_json(schema = fields, type = "ellmer") |>
  send_prompt(chat)
```

To see the tool call and its reply, inspect the saved ellmer chat with
`lookup$ellmer_chat$get_turns()`.

## Show a reply as it arrives

For an app where someone is waiting for a long reply, you can start
showing text while the model is still writing. A streaming callback
decides where the text goes. This one prints it in the console.

``` r

provider <- llm_provider_ellmer(chat)
provider$stream_callback <- function(chunk, meta) cat(chunk)
send_prompt(
  paste("Summarize this note.", note),
  provider,
  stream = TRUE,
  verbose = FALSE
)
```

Streaming a structured answer requires ellmer 0.5.0 or later and model
support. See
[`?llm_provider_ellmer`](https://kennispunttwente.github.io/tidyprompt/reference/llm_provider_ellmer.md)
for stream cancellation and partial replies. For a Shiny example, run
[`vignette("streaming_shiny_ipc")`](https://kennispunttwente.github.io/tidyprompt/articles/streaming_shiny_ipc.md).
