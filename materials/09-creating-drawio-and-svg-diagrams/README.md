# Creating Draw.io and SVG Diagrams

## Estimated time impact

These are directional estimates for one engineer creating a clean architecture or workflow diagram in two reusable formats.

| Measure | Approximate time |
| --- | ---: |
| Manual engineering time | 45-90 minutes |
| AI-assisted engineer time | 10-20 minutes |
| Estimated time saved | 35-70 minutes |

## Goal

Show how Codex can quickly create a meaningful engineering diagram as both a diagrams.net `.drawio` file and a standalone `.svg` file.

## Recommended use case

Create a Feedback Hub workflow diagram that connects the product flow from idea submission to shipped status.

This is a good demo because:

- The output is visual and easy to judge.
- The diagram is grounded in the same Feedback Hub narrative as the earlier sessions.
- `.drawio` is editable in diagrams.net.
- `.svg` is easy to open in a browser, embed in docs, or include in a README.

## Reference artifacts

Use [venkatesh-mohanram/feedback-hub](https://github.com/venkatesh-mohanram/feedback-hub) as the reference repository for this session.

The PRD, spec, and code examples are available here:

- PRD: [https://github.com/venkatesh-mohanram/feedback-hub/tree/main/prd](https://github.com/venkatesh-mohanram/feedback-hub/tree/main/prd)
- Spec: [https://github.com/venkatesh-mohanram/feedback-hub/tree/main/spec/feedback-hub](https://github.com/venkatesh-mohanram/feedback-hub/tree/main/spec/feedback-hub)
- Code: [https://github.com/venkatesh-mohanram/feedback-hub/tree/main/src](https://github.com/venkatesh-mohanram/feedback-hub/tree/main/src)

## Copy-ready prompt

```text
Create two diagram files for Feedback Hub:

1. diagrams/feedback-hub-workflow.drawio
2. diagrams/feedback-hub-workflow.svg

Both files should show the same simple left-to-right workflow:

Feedback submitter -> Feedback Hub UI -> localStorage prototype store -> Product manager review -> Status lifecycle -> Shipped outcome

Also show these supporting concepts without making the diagram crowded:
- Customer-facing teams use the hub to find existing requests.
- Users can vote instead of creating duplicate requests.
- Future Jira integration can receive planned or in-progress items.

Design requirements:
- Keep it fast and simple: no more than 8 main boxes.
- Use clear labels that can be read in a presentation.
- Use a restrained professional color palette.
- Avoid external images, icon fonts, or remote assets.
- Make the .drawio file valid diagrams.net XML.
- Make the .svg file standalone and directly openable in a browser.
- Use the same layout and wording in both files.

After creating the files, tell me:
- which files were created,
- how to open the .drawio file,
- how to preview the .svg file,
- and any assumptions you made.
```

## Expected output

Codex should create:

```text
diagrams/feedback-hub-workflow.drawio
diagrams/feedback-hub-workflow.svg
```

The diagram should make the feedback loop easy to explain:

1. A submitter shares an idea.
2. The app stores and displays feedback locally.
3. Other users search and vote.
4. Product reviews demand.
5. Items move through lifecycle status.
6. Shipped work closes the loop.
7. Jira is shown as a future integration path, not required for the prototype.

## How to preview

Open the SVG directly in a browser:

```bash
open diagrams/feedback-hub-workflow.svg
```

Open the `.drawio` file in diagrams.net:

```text
https://app.diagrams.net/
```

Then choose `File` -> `Open From` -> `Device` and select:

```text
diagrams/feedback-hub-workflow.drawio
```

## Takeaways

- Codex can generate editable architecture artifacts, not just prose or code.
- A `.drawio` file is useful for continued editing.
- An `.svg` file is useful for docs, READMEs, presentations, and quick preview.
- Keeping the diagram small makes generation faster and the output easier to review.

