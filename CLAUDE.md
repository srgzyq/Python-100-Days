# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## What this repository is

**Python - 100天从新手到大师** ("Python - 100 Days from Novice to Master") by 骆昊 (jackfrued).
It is a **curriculum**, not an application. The primary deliverable is a sequence of
Markdown lessons (in Chinese) that take a reader from Python basics through web
development, crawlers, data analysis/ML, and interview prep. Each lesson is
paired with runnable example code.

Because it is teaching material, correctness *and clarity* of the examples both
matter. Changes should preserve the pedagogical intent: simple, readable,
well-commented code that illustrates one concept at a time.

## Repository layout

Content is organized into day-range directories. Each directory typically holds:
- one or more lesson `.md` files (the tutorial text),
- a `code/` subdirectory with example programs, and
- a `res/` subdirectory for images/assets used by the Markdown.

| Directory   | Topic                                                        | Code? |
|-------------|-------------------------------------------------------------|-------|
| `Day01-15`  | Python language basics (one lesson per day, `01`–`15`)       | yes (`code/Day01`…`Day15`) |
| `Day16-20`  | Python language advanced topics                             | yes   |
| `Day21-30`  | Web front-end overview (HTML/CSS/JS)                        | docs only |
| `Day31-35`  | Linux operating system                                      | yes   |
| `Day36-40`  | Relational DB (MySQL) and NoSQL                            | yes   |
| `Day41-55`  | Django web development — the largest code section          | yes (`shop`, `polls_origin`, `shop_origin` Django projects) |
| `Day56-60`  | Flask web development                                       | docs only |
| `Day61-65`  | Tornado (async web, WebSocket)                             | yes (`hello-tornado`, `project_of_tornado`) |
| `Day66-75`  | Web crawlers / scraping (requests, Scrapy)                 | yes (`douban`, `image360` Scrapy projects + async examples) |
| `Day76-90`  | Data analysis & machine learning (NumPy, Pandas, sklearn, TensorFlow) | docs only |
| `Day91-100` | Team projects, Docker, MySQL tuning, deployment, interview questions | docs only |
| `公开课`     | Public-course materials (`文档`, `视频`)                     | docs |
| `番外篇`     | Bonus articles (blogging, interview Q&A, "pitfalls", etc.) | mixed |

Root-level reference docs worth knowing:
- `README.md` — the master table of contents / syllabus (very long).
- `更新日志.md` — changelog.
- `PEP8风格指南.md`, `Python编程惯例.md`, `Python之禅.md` — style/idiom guides.
- `Python参考书籍.md`, `玩转PyCharm.md` — supplementary references.

There is **no** top-level build system, root `requirements.txt`, test suite, CI
config, or package definition. Dependencies exist only inside individual project
folders (see below).

## Conventions to follow

### Lesson code files (`Day*/code/`)
Standalone example scripts follow a consistent module-docstring header. Match it
when adding or editing examples:

```python
"""
一句话说明这个程序做什么

Version: 0.1
Author: 骆昊
Date: 2018-02-26
"""
```

- Comments and prose are written in **Chinese** — keep it that way for
  consistency with surrounding material.
- Files are named descriptively in lowercase (`hello.py`, `peppa_pig.py`).
- Examples target readability over cleverness; prefer straightforward code that
  matches the concept the lesson is teaching. See `Python编程惯例.md` and
  `PEP8风格指南.md` for the house style.
- Scripts are run directly, e.g. `python3 Day01-15/code/Day01/hello.py`. There is
  no packaging or import graph between example files unless a lesson explicitly
  builds one.

### Markdown lessons
- Written in Chinese, GitHub-flavored Markdown.
- Image references are relative paths into the sibling `res/` directory
  (e.g. `![](./res/xxx.png)`). When adding images, put the asset in the correct
  `res/` folder and reference it relatively.
- Keep the numbering/naming scheme (`NN.标题.md`) intact; `README.md` links to
  these paths, so renaming a lesson means updating `README.md` too.

## Embedded projects (have their own dependencies)

These are the only places with dependency/setup files. Work inside the project
folder, not from the repo root.

- **Django** (`Day41-55/code/shop`, `Day41-55/code/shop_origin`,
  `Day41-55/code/polls_origin`): standard Django layout with `manage.py`.
  Run with `python manage.py runserver` from inside the project directory.
- **Tornado** (`Day61-65/code/hello-tornado`, `Day61-65/code/project_of_tornado`):
  each has its own `requirements.txt` (Tornado 5.1.x, PyMySQL, aiomysql, etc.).
  `pip install -r requirements.txt` inside the folder.
- **Scrapy** (`Day66-75/code/douban`, `Day66-75/code/image360`): standard Scrapy
  projects with `scrapy.cfg`. Run with `scrapy crawl <spider>` from the project
  root.

These projects were authored around 2018–2019; pinned versions are old. Don't
"upgrade" pins unless a task explicitly asks — the code and lessons assume those
versions.

## Git workflow

- `.gitignore` covers `venv`, `.idea`, `__pycache__`, `*.pyc`, and VS Code files.
  Never commit virtualenvs, caches, or editor state.
- Commit messages in this repo are short and in Chinese (e.g. "更新了部分文档",
  "更新了QQ群信息"). Match that style for content updates.
- Do not create pull requests unless explicitly asked.

## Working guidance for AI assistants

- This is educational content — **preserve the teaching intent**. Favor small,
  clear, well-commented examples over "production-grade" abstractions.
- Keep Chinese-language prose and comments in Chinese; don't translate existing
  content to English unless asked.
- When editing a lesson, check whether `README.md` (the syllabus) and any
  `res/` image references need to stay in sync.
- There is no automated test/lint gate. Validate example scripts by running them
  directly with `python3` where feasible; validate embedded projects using their
  own framework tooling (`manage.py`, `scrapy`, etc.) inside their folders.
