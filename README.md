![The Synthetic Studio](images/banner.png)

# The Synthetic Studio

The Synthetic Studio is how WaterBoys runs its research, projects and studio operations alongside the people in the studio. It began as a set of separate assistants, one for each studio role, and has settled into a single Studio Manager that works through defined skills. Running the studio this way taught us that one manager with skills it can build, refine and extend as the work grows holds up better than many separate personas, which tended to drift from their roles and were harder to keep in step.

This repository shares that structure as a template, so other studios and designers can see how it is put together and adapt it to their own practice. It is written to be platform agnostic: the root file is plain Markdown, and the skills are plain folders, so the template can sit under whichever model or tool a studio already uses.

### How it is organised

```
synthetic-studio/
├── Synthetic Studio.md     The root file: who the studio is, how the Studio Manager works, and the rules it follows
├── skills/                 One folder per skill, each with a skill.md describing when and how to use it
│   ├── product-industrial-design/
│   ├── app-digital-systems/
│   └── creative-art-direction/
└── images/
```

The Studio Manager reads `Synthetic Studio.md` first, then draws on a skill when a task calls for it. A skill describes a kind of work, the inputs it expects, the steps it follows and what it hands back for a person in the studio to review.

### Skills

The skills for technical work are being built one discipline at a time, and each folder is a placeholder until its skill is defined and tested in the studio's own projects.

| Skill | What it will cover | Status |
| --- | --- | --- |
| Product and industrial design | Concept-level product work: visualizing briefs as low, medium and high fidelity renders, 3D and Blender work, and technical specs grounded in industrial design fundamentals | Placeholder, first in line |
| App and digital systems | App prototyping, design systems and the digital side of studio projects, drawing on work such as the WSTED demo | Placeholder |
| Creative and art direction | Art direction, imagery and the studio's visual language across the site, Studio Notes and decks | Placeholder |

### Related

- [itsthewaterboys.com](https://itsthewaterboys.com), where the studio's research write-up on the Synthetic Studio will sit
- [Studio Notes](https://itsthewaterboys.substack.com), the studio's newsletter
- [WaterBoys on GitHub](https://github.com/itsthewaterboys)

### License and use

The writing, images and other non-code files here are shared under [CC BY-NC 4.0](LICENSE.md), so you can share and adapt them with credit for non-commercial use. Any code is shared under the [PolyForm Noncommercial License 1.0.0](LICENSE-CODE.md).

For commercial use, or to talk about the Synthetic Studio, write to studio@itsthewaterboys.com.
