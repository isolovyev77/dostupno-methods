# How Dostupno uses AI

[Русская версия](AI-ARCHITECTURE.ru.md) · [Evaluation methodology](methods/en/evaluation-methodology.md)

## From observation to decision

1. The browser visits sampled pages in the selected modes. Rules record observable properties of elements. The report describes coverage, including states that could not be tested.
2. The system groups findings and associates them with locations and available evidence. A check that failed to run must remain identifiable.
3. A model helps explain findings or suggests items for manual review. A reviewer compares each suggestion with the original element and the applicable criterion. Testing with participants establishes whether they can complete a task independently.
4. The remediation specification describes the expected behaviour and how to retest it. Changing a deadline does not change whether a requirement has been met.

## Model roles and limitations

Configuration as of 23 December 2026. Actual calls depend on page content and available evidence.

| Task | Model | How to verify |
|---|---|---|
| Explain an observed barrier and suggest a repair | GigaChat-Pro | Compare the explanation with the rule and the element. Check that the change preserves the intended action. |
| Review text, labels and images | GigaChat-3-Ultra | Check the suggestion against the page context and the user’s task. |
| Review keyboard focus visibility | GigaChat-3-Ultra | Compare screenshots of the same element with and without focus. Repeat the Tab navigation. |

Example. A browser rule detects an icon button with no accessible name. A model might suggest “Search”. If the button opens filters, that label would mislead people. A reviewer checks the action, chooses “Open filters” and verifies the screen reader announcement after the change.

## Replacing a model

An adapter separates model requests from assessment rules. Text adapters include services hosted in Russia such as YandexGPT and locally hosted models via Ollama. Image review requires a separately tested vision model. Adapter availability alone establishes neither equivalent quality nor offline operation.

For a deployment with data residency requirements, check the entire processing path, including translation, fallback calls and logs. Restrict processing to approved systems. Exclude form values, identifiers, secrets and personal data. Inspect images and text excerpts separately. If transfer cannot be made safe, assign the check to a person.

### Acceptance tests

- Record the model version, settings, rules, browser modes and anonymised examples with expected outcomes. Compare both models on identical examples.
- Include a named button, an unnamed button and a hidden button. A hidden control excluded from the accessibility tree is outside the scope of the button name rule. Missing evidence leaves a check unverified.
- Test missing images, malformed responses, provider outages and translation. Preserve identifiers, counts, links and uncertainty across languages.
- Compare false findings, missed barriers, the proportion of unsupported conclusions and the usefulness of recommendations in both languages. Define acceptance criteria in advance. Restore the previous configuration if results deteriorate.

The methodology does not require any particular model.
