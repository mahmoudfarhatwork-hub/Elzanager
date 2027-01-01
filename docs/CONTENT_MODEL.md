# Learning Content Model

## Resource types

| Type | Stored content | Required metadata |
|---|---|---|
| Lecture file | File or authorized file reference | Title, course, lecture, source, rights status |
| Explanation video | External URL | Title, platform, creator, course, lecture |
| Summary | Text or document | Author, source lecture, review status |
| Question | Structured question and answer data | Type, topic, difficulty, source, answer/rubric |
| Practice exam | Set of questions and settings | Scope, duration, scoring, availability |
| Study note | Student-owned notes | Owner, visibility, linked topic |

## Resource lifecycle

```text
Submitted → Under review → Approved → Published
                    └────→ Rejected / Needs correction
Published → Updated / Archived
```

## Provenance and quality

Every shared academic resource should record:
- Who submitted or authored it.
- Where it came from.
- Which course and lecture it belongs to.
- Whether it is faculty-issued, student-created, or an external resource.
- Whether the contributor has permission to share it.
- When it was last reviewed.
- Whether it is current for the selected curriculum version.

## File handling

- Validate file type and size before accepting uploads.
- Scan uploads for malware before making them available.
- Avoid public exposure of private or personally identifying information.
- Keep original files immutable where practical; publish corrected versions with history.
- Use access controls appropriate to the rights and intended audience.

## Video links

- Store canonical external links and show the original creator/platform.
- Check for malformed or unavailable links.
- Do not mirror video content without explicit rights.

## Questions and answers

- Separate question content from answer keys and marking rubrics.
- Keep answer visibility configurable by practice mode.
- Record edits to questions and correct answers.
- Require review before a question is included in official-looking mock exams.
- For essay questions, use a marking rubric rather than pretending all answers have one exact wording.

## Academic integrity

The platform is for learning and revision. Do not publish leaked exams, confidential assessments, or materials shared in breach of academic rules. Clearly label practice questions and mock exams as unofficial unless formally authorized.
