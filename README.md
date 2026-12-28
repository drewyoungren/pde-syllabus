# APMA E3102 syllabus — Spring 2027

PreTeXt project `pde-syllabus`, modeled on the neighboring `mvc-syllabus` article: Basic Info, Course Content, Schedule, and Course Policies. The schedule uses topic subsections and a dated assemblage for each lecture, as in MVC.

## Build and preview

```sh
python -m pip install -r requirements.txt
pretext build web
pretext view web
```

Optional PDF build (requires a working LaTeX installation): `pretext build print`.
On this computer, the existing PreTeXt environment can be selected with `PYENV_VERSION=pretext pretext build web`.

## Edit

- `source/main.ptx`: article identity and section order.
- `source/basics.ptx`: instructor, meetings, text, and logistics.
- `source/content.ptx`: description, learning goals, proposed assessment.
- `source/schedule.ptx`: dated readings, lecture topics, recess, and exam.
- `source/policies.ptx`: draft policies and unresolved decisions.

Meetings: **Monday/Wednesday, 2:40–3:55 p.m.**, January 20–May 3, 2027. There are **28 meetings**, including one in-class midterm on **Wednesday, March 10** (meeting 15, the last class before spring recess). No meetings March 15 or 17. The final remains unassigned within May 7–14.

## Basis for the proposal

- Columbia University Registrar, [academic calendar](https://registrar.columbia.edu/content/academic-calendar), Spring 2027, checked November 19, 2026: classes January 19–May 3; spring recess March 15–19; study days May 4–6; finals May 7–14. School-specific drop and grading-option dates are deliberately left to the filtered calendar.
- Shared materials: `/Users/drew/Downloads/PDEs/Syllabus-3102-2026.tex`, with the accompanying lecture-note collection. The prior syllabus supplies the broad sequence: heat/Laplace, Fourier series, waves/Sturm–Liouville, higher dimensions, forcing/Green's functions, transforms, characteristics. Its old instructor, room, dates, and grading rules are not adopted.
- Richard Haberman, *Applied Partial Differential Equations with Fourier Series and Boundary Value Problems*, fifth edition (2013). Reading references were checked against the shared fifth-edition textbook's contents, correcting old section mismatches (notably orthogonality and Laplace problems).

The proposal retains the previous course's analytical emphasis, with selected coverage of Chapters 1–5, 7–10, and 12. Chapter 6 numerical methods are outside the core plan. Cylindrical/spherical material is a short survey; an applications workshop and final review provide flexibility. The midterm covers assigned material through Chapter 5. Weekly problem sets and a cumulative final are proposed; grade weights, homework deadlines, exam rules, room, TA staffing, office hours, and detailed policies remain open.

The shared textbook, exams, and lecture PDFs are reference materials and are not copied into this public-facing project. Unused starter files and the sample image remain unreferenced.
