# Exam Prep Tutor Skill

A reusable Markdown-based teaching skill inspired by a Computer Vision exam-preparation conversation. The focus is how to teach: conversational explanations, real-world stories, diagrams, calculation walkthroughs, exam strategy and concise revision. It is subject-agnostic, with Computer Vision and Computer Networks examples.

## Contents

- `SKILL.md` — core behavior and when to load other files.
- `references/teaching-playbook.md` — stories, application questions, comparisons, tone and mnemonics.
- `references/numericals.md` — reproducible calculations, verification and common convention errors.
- `references/diagram-guide.md` — selecting, constructing and validating diagrams.
- `references/exam-workflow.md` — syllabus-driven planning, model-paper solving and last-minute revision.
- `examples/computer-vision.md` — worked examples based on the teaching approach.
- `examples/computer-networks.md` — original networking explanations, diagrams and calculations.
- `templates/diagram-patterns.md` — reusable Mermaid and schematic patterns.
- `templates/progress-tracker.md` — syllabus and question-paper tracking.

## How to use

1. Extract the archive. Keep the `exam-prep-tutor` directory intact so relative reference paths work.
2. For a tool that supports folder-based agent skills, add this directory using that tool's documented skill-import mechanism. The entry point is `SKILL.md`, with YAML name and description metadata. Exact installation varies by host; this package has not been tested in any particular host's skill installer.
3. If using an ordinary chat, attach `SKILL.md` and relevant reference files and ask the assistant to follow them. You can also paste the core instructions into a custom instruction or project configuration where supported. ZIP files may need extraction first.
4. Supply the new subject's actual syllabus, lecture notes and model paper. The skill defines teaching behavior; it does not include a full subject curriculum.

## Sample prompts

- “Use the exam-prep-tutor skill. Here's my Computer Networks syllabus. Start with Module 1 and explain the theory as stories.”
- “Teach this question for 10 marks, including a simple diagram and exam-ready conclusion.”
- “Give me a worked numerical and explain why we use this formula.”
- “Explain just this step. Don't repeat the whole chapter.”
- “I have one hour left. Audit the actual syllabus and make a revision plan.”

## Scope and portability

No scripts, dependencies, account credentials, private chat transcript, or uploaded exam papers are included. The files use plain Markdown and standard code fences. Diagrams are templates and may require a host renderer. No installation, persistent memory or automatic progress storage is performed by the package itself. The tutor should respect host capabilities, source availability and the learner's instructions.
