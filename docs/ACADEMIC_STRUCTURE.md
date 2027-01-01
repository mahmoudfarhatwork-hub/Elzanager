# Academic Structure

## Goal

Represent the real Faculty of Veterinary Medicine curriculum at Mansoura University in a flexible hierarchy.

## Proposed hierarchy

```text
Faculty
└── Academic year
    └── Semester
        └── Subject / Course
            └── Unit / Topic (optional)
                └── Lecture
                    ├── Files
                    ├── Video links
                    ├── Summaries
                    ├── Questions
                    └── Revision resources
```

## Data rules

- Use stable IDs for academic years, semesters, subjects, topics, and lectures.
- Keep display names separate from IDs so names can be corrected without breaking links.
- Support Arabic and English labels where useful.
- Allow courses to change between academic years without deleting historical material.
- A lecture may have multiple files, video links, summaries, and question sets.
- A resource may be tagged to more than one topic when academically appropriate.
- Record the academic year / curriculum version to which a resource applies.

## Curriculum verification

Do not populate the full curriculum from assumptions or unofficial memory. Verify course names, semester placement, lecture titles, and ordering against current faculty documents or an authorized academic source.

## Initial content import

For each imported resource, capture:
- Academic year and semester.
- Subject/course.
- Lecture/topic.
- Resource type.
- Original title and file/link.
- Source and contributor.
- Date added and last reviewed.
- Permission / rights status.
- Review status.

## Change management

When the faculty changes a course structure, preserve the previous curriculum mapping and migrate content explicitly. Do not silently relabel old materials as current.
