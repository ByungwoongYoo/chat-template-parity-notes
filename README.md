# Checking whether a chat template keeps a late system message

A client can send the same message list to two local runtimes and get different prompts. One developer reported that a second system message made one model template reject the request, while another template silently dropped later system or developer messages. [Client report](https://www.reddit.com/r/LLMDevs/comments/1xrozdl/two_local_models_chat_templates_broke_my_agent/)

## Check a runtime change

Start two local `llama-server` instances with the same model revision, one on port 8080 and one on port 8081. To check a runtime upgrade, keep the template and startup options fixed. To check a template edit, keep the runtime build and other options fixed.

Save this invented conversation as `late-system.json`. For a control, save a copy as `control.json` with the `LATE_NOTE_271` message removed.

```json
{
  "messages": [
    {"role": "system", "content": "Use plain language."},
    {"role": "user", "content": "What color is a ripe lemon?"},
    {"role": "assistant", "content": "Yellow."},
    {"role": "system", "content": "LATE_NOTE_271: Keep the next answer brief."},
    {"role": "user", "content": "What color is a ripe lime?"}
  ]
}
```

```sh
curl -sS -i -H 'Content-Type: application/json' --data-binary @control.json http://127.0.0.1:8080/apply-template
curl -sS -i -H 'Content-Type: application/json' --data-binary @control.json http://127.0.0.1:8081/apply-template
curl -sS -i -H 'Content-Type: application/json' --data-binary @late-system.json http://127.0.0.1:8080/apply-template
curl -sS -i -H 'Content-Type: application/json' --data-binary @late-system.json http://127.0.0.1:8081/apply-template
```

Check that both servers return a prompt for the control. For the second fixture, record an explicit template rejection as an error. On a successful response, look for the marker in the JSON `prompt` field and record whether it was kept or dropped. Resolve connection errors before drawing a conclusion. Run a separate copy with `developer` as the late message's role if the client uses that role. If both runtimes expose input IDs and share a tokenizer vocabulary, compare the token sequences as well. Record the model revision, the runtime builds and any template overrides. These checks concern prompt construction. The marker alone says nothing about how the model will answer. [llama.cpp server endpoint](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md#post-apply-template-apply-chat-template-to-a-conversation)

## Existing tools and a release decision

- Template Studio compares token IDs for Transformers, llama.cpp and vLLM and reports the position of the first difference. Its `compare_token_renders` validates messages before calling an engine, and the pinned validator rejects a `system` role outside the first turn. Use the direct endpoint check above to see how the runtime itself handles that input. [Comparator source](https://github.com/ranjankumar-gh/template-studio/blob/1ff81341fa0a9e23b385c8ec64d89b6ab231b5c8/templatestudio/serving.py) · [Message validator](https://github.com/ranjankumar-gh/template-studio/blob/1ff81341fa0a9e23b385c8ec64d89b6ab231b5c8/templatestudio/messages.py)
- Eleanity provides a CLI for template and token comparisons, plus YAML fixtures that accept string roles. Its cross-runtime example documents where token or template observations are unavailable. This review checked the code and documentation. The fixture above has not been run across those engines as part of this review. [Eleanity README](https://github.com/TheusHen/eleanity/blob/d741e0dfb7b6e4a1ef4118f1bbeadbad7806553f/README.md) · [Scenario schema](https://github.com/TheusHen/eleanity/blob/d741e0dfb7b6e4a1ef4118f1bbeadbad7806553f/schemas/scenario.schema.json)

A general comparison CLI can wait. The smallest useful work would be a regression fixture that distinguishes a runtime rejecting the request from a successful render that loses a message, with one case where both versions render it correctly. An upstream fixture or documentation change is a good first home for that result.
