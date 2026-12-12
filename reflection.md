# Part 2: Reflection Document

## Part A — AI Grading Reflection

### A1. AI Model 1 — Summary
* **AI Model Used:** ChatGPT (OpenAI)
* **Suggested Scores by Category:**
  * **Content & Presentation:** 14 / 25
  * **GitHub Collaboration:** 17 / 25
  * **AI Evaluation Setup:** 5 / 25 (Provisional — could not verify repository folder contents)
  * **Reflection Quality:** 4 / 25 (Provisional — reflection document not yet completed/verified)
  * **Total Score:** 40 / 100 (Provisional)
* **Main Strengths Comments:**
  * **Appropriate Topic Selection:** Artificial Intelligence in Healthcare is relevant and practical for an introductory AI course (CEP 146).
  * **Specific Medical Applications:** Discusses concrete uses in radiology, cardiology, and surgery rather than speaking only in general terms.
  * **Balanced Perspective:** Acknowledges limitations such as diagnostic errors, legal/accountability issues, and outdated medical data rather than presenting AI as flawless.
  * **Clear Division of Responsibilities & GitHub Setup:** The README clearly lists team members and roles, includes the YouTube link and topic summary, and shows evidence of team discussions and issues.
* **Areas to Improve:**
  * **Complete Missing Documentation:** Upload and verify the AI evaluation prompts/responses and the final reflection document (which account for 50% of the grade).
  * **Recency of Sources:** The cited studies are from 2025, which falls outside the 6–12 month recency window given the current date of December 2026.
  * **Discussion Question & Video Verification:** Add a clear, thought-provoking discussion question at the end of the presentation and confirm that the video meets the 2:30–3:00 time limit with all members participating.
  * **Accuracy, Depth, and Grammar:** Tone down broad claims (e.g., stating AI is "remarkably accurate" or outperforms clinicians without statistics), expand on broader societal impacts (patient privacy, cost, access), fix grammar/typos on slides, merge a pull request, and close open GitHub issues.

   * ### A2. AI Model 2 — Summary
* **AI Model Used:** Claude (Anthropic)
* **Suggested Scores by Category:**
  * **Content & Presentation:** 14 / 25 (Provisional — video unseen)
  * **GitHub Collaboration:** 15 / 25 (Provisional — could not open Issues, PRs, Discussions, or commit history)
  * **AI Evaluation Setup:** Not scored (Blocked from opening the `AI_evaluation` folder)
  * **Reflection Quality:** Not scored (Blocked from opening the reflection file)
  * **Total Score:** 29 / 50 (on verifiable categories; estimated 70–85/100 if AI evaluation and reflection are strong, or 50–60/100 if weak)
* **Main Strengths Comments:**
  * **Clear Structure:** Follows a logical flow (benefits, diagnostics, limitations) supported by helpful speaker notes.
  * **Credible Academic Sources:** Uses two peer-reviewed 2025 papers with DOIs, and the cardiology and radiology examples trace directly back to them.
  * **Critical Thinking on Limitations:** Raising questions about accountability ("who is at fault if the AI errs?") and keeping models updated shows strong critical analysis.
  * **Tidy Repository Basics:** The main README includes team names, roles, a topic summary, and the YouTube link, alongside a separate `Research` branch.
* **Areas to Improve:**
  * **Add a Discussion Question:** Place a clear discussion question on the final slide (currently just "Thank you for listening!"), at the end of the video, and in the README.
  * **Narrow the Topic & Use 2026 Sources:** Focus on a specific recent development (e.g., AI medical scribes or radiology screening) using sources from the last 6–12 months.
  * **Fix Scientific Accuracy & Paraphrasing:** Soften the claim that diagnostic tools are "remarkably accurate" by including the caveat from our own `Source.md` (that a 2019 meta-analysis found 99% of imaging studies lacked rigorous methodology), remove unverified mentions of "genomes" on Slide 4, and rewrite text on Slides 2–3 that closely mirrors the abstract of Source 2.
  * **GitHub & Privacy Fixes:** Merge the `Research` branch into `main`, add sources to the README, ensure all members have commits and use a pull request, and remove student numbers from the public repository.
  * **Slide Polish:** Add visuals/diagrams instead of text-only bullets and proofread typos (e.g., "constantly change environment," "a issue," "Ai").

   * ### A3. Comparison — What Was Similar? What Was Different?
* **Where the Two AI Models Agreed:**
  * **Identical Content Score (14/25):** Both models gave the exact same score for Content & Presentation and cited the same core reasons: our 2025 sources are slightly outside the 6–12 month window for December 2026, our slides lack a visible final discussion question, and our claim that AI tools are "remarkably accurate" is too broad without supporting data.
  * **Praise for Structure and Balance:** Both praised the logical flow of our slides and appreciated that we addressed AI accountability and limitations rather than only its benefits.
  * **GitHub & Proofreading Feedback:** Both noticed the lack of visible pull requests, pointed out grammar/spelling errors on the slides, and noted that they could not verify the YouTube video or the `AI_evaluation` folder contents.
* **Where They Disagreed:**
  * **Scoring Approach on Unverified Work:** ChatGPT assigned low numerical scores (5/25 and 4/25) for the missing AI Evaluation and Reflection sections, resulting in a 40/100 total. Claude refused to assign numbers to unverified categories ("Not scored") and graded us out of 50 (29/50) while projecting what our final grade would be once those files were added.
  * **GitHub Collaboration Score (17/25 vs. 15/25):** ChatGPT was able to inspect our Issues and Discussions boards and gave us 17/25 for seeing team communication and open issues. Claude was blocked from viewing those tabs and noticed that our sources were still sitting on the `Research` branch rather than `main`, giving us 15/25.
* **Which AI Gave More Useful Feedback and Why:**
  * **Claude gave slightly sharper, more actionable critique on content accuracy**, while **ChatGPT gave better structural guidance on GitHub and project organization**. Claude cross-referenced our slides against our `Source.md` file line-by-line—catching that we ignored our own research caveat about 99% of imaging studies lacking rigor, pointing out an unsupported claim about "genomes," flagging close paraphrasing from an abstract, and warning us to remove student numbers for privacy. ChatGPT was more helpful in showing how to organize our `AI_evaluation` directory and prioritizing our next steps in a ranked table

   * ### A4. Do You Agree With the AI's Grade?
* **Is the AI's Suggested Grade Fair?**
  * Yes, the provisional scores are fair based on what the models could actually see at the time of testing. Because we ran the AI evaluations before uploading the completed AI evaluation files and this reflection document, it makes sense that both models deducted heavily or withheld points for Categories 3 and 4 (worth 50 points combined). Their 14/25 score for Content & Presentation is also fair because our slides left out a clear discussion question and used 2025 sources instead of 2026 ones.
* **What Surprised Us:**
  * We were surprised by how closely Claude compared our slide text against our `Research/Source.md` file. It caught that our own research notes mentioned a major flaw in AI imaging studies (99% lacking rigorous methodology), yet our slides called diagnostic AI "remarkably accurate." We were also surprised (and grateful) that Claude caught our student numbers being publicly visible in the repository.
* **What the AI Got Wrong, Missed, or Misunderstood:**
  * Neither AI could watch or verify our YouTube video because automated web fetches were blocked, so they assumed we might not have a discussion question or equal speaking participation based solely on the slide deck.
  * Claude was blocked from viewing our GitHub Issues, Discussions, and commit history, which caused it to miss the team communication and planning that ChatGPT was able to see.
  * ChatGPT gave us 5/25 and 4/25 for AI Evaluation and Reflection as if they were poorly done, even though they were simply not finished yet at the time we generated the evaluation.

### A5. What Would You Do Differently?
* **What We Would Change If We Redid the Project:**
  * **Include a Clear Discussion Question Everywhere:** Put a specific, thought-provoking question (such as who bears responsibility when a medical AI makes a diagnostic error) on the final slide, in the video outro, and in the README.
  * **Use 2026 Sources & Narrow the Focus:** Replace or supplement our 2025 papers with a specific 2026 healthcare AI development so it strictly meets the 6–12 month recency rule.
  * **Align Slides with Research Nuance:** Replace broad claims like "remarkably accurate" with balanced, evidence-backed statements from our research, paraphrase slide text cleanly, and add visuals/diagrams to break up text-heavy slides.
  * **Follow Full GitHub Workflow & Privacy Practices:** Merge the `Research` branch into `main` using a formal pull request, ensure every member has visible commits, close completed issues, and remove student ID numbers from the public README.
* **What Is NOT Worth Changing:**
  * **Our Core Topic and Structure:** Both models agreed that "AI in Healthcare" and our progression from benefits to real-world diagnostic examples (radiology, cardiology, surgery) to ethical/legal limitations worked very well. Keeping that core structure and balanced perspective is worth preserving rather than starting over with a brand-new topic.
 
  * ## Part B — AI Research Assistance Reflection

### B1. How You Used AI During Research
* **AI Tools Used:** ChatGPT and Claude
* **Specific Tasks:**
  * **Brainstorming & Topic Scoping:** Exploring real-world applications of artificial intelligence in medicine (such as radiology imaging, cardiology diagnostics, and surgical assistance) and identifying ethical limitations like legal accountability and outdated training data.
  * **Structuring & Drafting:** Organizing our presentation flow (introduction, benefits, applications, limitations, conclusion) and refining speaker notes into clear, introductory-level language.
  * **Project Review & Quality Assurance:** Using both ChatGPT and Claude as mock college instructors with the official CEP 146 rubric to audit our slides, GitHub repository, and research sources before final submission.

   * ### B2. What Worked Well
* **Most Useful Assistance:** Using AI to simulate a strict rubric-based grading review before our final deadline was the most helpful part of the process. It acted like a second pair of eyes across our slides, speaker notes, and GitHub repository simultaneously.
* **Specific Example:** When we provided Claude with our repository link and grading rubric, it cross-checked our `PresentationSlides.pptx` against our `Research/Source.md` file. It pointed out that our slide claimed AI diagnostics were "remarkably accurate" while our own research notes documented that 99% of imaging studies lacked rigorous methodology—and it also spotted that our student numbers were exposed in a public GitHub repo. Catching both scientific overstatements and a privacy issue before final submission was genuinely valuable.

* ### B3. What Did Not Work Well
* **Limitations & Unhelpful Outputs:** Because AI tools face technical restrictions when accessing external links (like YouTube videos and private/nested GitHub tabs), they struggled to evaluate parts of our project that lived outside the main page and slide text. Additionally, early AI brainstorming tended to produce overly broad, optimistic statements about AI accuracy in medicine without citing specific 2026 studies.
* **What We Had to Double-Check or Do Ourselves:**
  * **Finding and Verifying Academic Sources:** We had to search for, read, and verify real peer-reviewed medical papers (such as our 2025 reviews in *Health Science Reports* and *Frontiers in Digital Health*) ourselves to ensure our medical examples (like atrial fibrillation detection) were real and accurate.
  * **Verifying Repository & Video Requirements:** Because Claude could not open our GitHub Discussions, Issues, or YouTube video, and ChatGPT could not watch the video, we had to manually verify our video length, member speaking roles, GitHub pull requests, and README links ourselves rather than relying on the AI's provisional grades.
 
  * ### B4. Overall Reflection
* **How AI Changed How Our Group Worked:** Using AI allowed us to organize our presentation structure quickly and test our work against the grading rubric before submitting. Instead of guessing whether our slides and GitHub repository met every requirement, we got immediate, detailed feedback on weak spots.
* **What We Would Do Differently Next Time:** Next time, we would use AI earlier in the research phase to help locate recent (within 6–12 months) peer-reviewed case studies, and we would paste our full video transcript and repository contents directly into the evaluation prompt so the AI does not get blocked by link restrictions. We would also reserve AI for brainstorming and feedback rather than relying on it for wording, ensuring all slide text is written cleanly in our own words.
* **Most Important Lesson About AI as a Tool:** The biggest takeaway is that AI is a powerful reviewer and brainstorming partner, but it is not a replacement for human verification. AI can miss context when links are blocked, overlook nuances in academic studies, or generate overly general claims—so human judgment, fact-checking, and careful proofreading remain essential.

