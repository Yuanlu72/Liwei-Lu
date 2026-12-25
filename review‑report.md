# Review report

## Scope and sources
- File / section: quick‑start.md, Task 3 — Export Canva Files in Multiple Formats for Submission
- Product context: Canva graphic design web platform; Markdown beginner guide hosted on GitHub
- Audience: College student beginners without professional design experience
- Verified source URLs: Project self‑test observation on Canva desktop web

## AI review and my decision
- Tool / date: Doubao, 2026‑12‑25
- Input passage:
> Task 3: Export Canva Files in Multiple Formats for Submission
>
> Before you start
> Make sure your design is finalized and no further editing is needed. This task helps users export files for homework, presentations, or posting.
>
> Numbered steps
> 1. Finish and preview your Canva design on the editing page.
> 2. Click the “Share” button on the top right, then select “Download”.
> 3. Open the file format dropdown menu.
> 4. Choose your required format: PNG, JPG, PDF, or PPT.
> 5. Adjust optional settings such as image quality or page range.
> 6. Click the “Download” button to save the file to your device.
>
> Success check
> The file is successfully saved to your local folder in the correct format and clear quality, ready for course submission.

‑ AI suggestions received:
1. Make the success‑check more actionable: Replace original success‑check with “Open your downloaded file locally to confirm it uses your target format and displays correctly for course submission.”
    ‑ Reason: The phrase "clear quality" is subjective. Opening the output file gives beginners concrete validation criteria.
    ‑ Needed check: Perform real file export from desktop Canva web.
2. Note that Canva download menu label shows "PPTX" instead of "PPT".
    ‑ Reason: UI label mismatch may confuse students looking for the option.
    ‑ Needed check: Inspect format dropdown menu inside Canva editor.
3. Warn that "page range" setting is unavailable for some export formats.
    ‑ Reason: Export settings change depending on selected output file type.
    ‑ Needed check: Toggle different export formats and observe available options.

‑ One suggestion recorded in detail:
> Replace current Success‑check text with: “Open your downloaded file locally to confirm it uses your target format and displays correctly for course submission.”

‑ Decision and reason:
> Accept suggestion 1; Revise suggestion 2; Reject suggestion3.
> Reason:
> 1. Accept: Rewrite success‑check. This provides tangible validation for student users without modifying operational steps or Canva UI facts. I applied this edit to quick‑start.md.
> 2. Revise: I will not change quick‑start main steps. Instead, I add a small hint about PPTX label inside faq.md to keep quick‑start concise.
> 3. Reject: Adding page‑range warning would over‑complicate quick‑start; edge‑case details belong to FAQ instead of step‑by‑step quick start.

‑ Follow‑up:
 ‑ Proposed text applied to quick‑start.md: Yes

## Feedback and checks
‑ Session7 PR URL: https://github.com/Yuanlu72/Liwei-Lu/pull/1
‑ Peer feedback: Great work! The FAQ is clear and well organized, and the questions are very helpful for beginners. The README link is correct, and everything looks good to me. I approve this PR!
‑ My response to peer: Thank you for your careful review and positive feedback! I’m glad the FAQ content and README links work well for Canva beginner students. I will keep documentation focused on desktop‑web user experience.

‑ Actual tests and results:
1. Test README navigation: README links pointing to quick‑start.md and faq.md function correctly
2. Test FAQ content: Three FAQ answers are verified against Canva desktop web
3. Test quick‑start.md Task‑3 export workflow: Steps tested on desktop Canva web, download workflow works as written. New revised success‑check works for student testing.

## Limits
‑ Mobile Canva app interface is **not tested**. All instructions target desktop web‑browser users only.
‑ Export format names and optional settings may shift after future Canva platform updates.
‑ Tasks1 and Task2 in quick‑start are read‑through reviewed, no full hands‑on re‑test performed in this session.
‑ No test is marked as passed without actual manual verification.
