
## 2024-06-05 - Explicit Form Labeling
**Learning:** React form inputs without explicit `id` to `htmlFor` associations are completely invisible to screen readers, and lack click-to-focus capabilities, degrading usability for everyone.
**Action:** Always provide unique `id`s for inputs and explicitly reference them with `htmlFor` on the corresponding `<label>`. For inputs where visual labels are intentionally omitted, use a visually hidden label with `className="sr-only"`.
