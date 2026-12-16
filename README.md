# Robotics & A.I. Lab. (Jekyll + Bootstrap)

Jekyll lab website using Bootstrap styling. Home, People, Research and Publications are available in English and Korean.

## Korean pages

The Korean version of a page uses the same path under `/ko/`, with `lang: ko`.
When both pages exist, the navigation and search metadata link them automatically.
The student and alumni pages share `_data/people.yml`. Use `name_ko`, `role_ko`,
`dept_ko` and `period_ko` for Korean text. Missing translations fall back to the
original text. Research keywords and thesis titles use `focus_en` in both languages.

## Local Preview

```bash
bundle install
bundle exec jekyll serve
```

## Publications (YAML)

Both Publications pages use `_data/publications.yml`. Each section has an English `title` and a Korean `title_ko`. Add each citation just once, in its original language.

## Courses (YAML)

Edit `/_data/courses.yml` to update the Courses page. This file is the single source of truth.

## Research (YAML)

- `_data/research.yml`: edit the English research topic and its `ko` translation together. The Korean card reuses the main image unless it has its own `ko.image`.
- `_data/projects.yml`: list projects under `ongoing` or `completed`. Use `YYYY-MM` or `YYYY-MM-DD` for dates. Add `featured` to an ongoing project to show its goal and the lab's role above the table. Both languages share the official Korean project and agency names.
- `_data/equipment.yml`: edit equipment in one place for both languages. Add `alt_ko` for Korean image descriptions.

## Pages

- Home: `index.md`, `ko/index.md`
- People: `people.md`, `people/`, `ko/people.md`, `ko/people/`
- Research: `research.md`, `ko/research.md`
- Projects: `projects.md`, `ko/projects.md`
- Equipment: `equipment.md`, `ko/equipment.md`
- Publications: `publications.md`, `ko/publications.md`
- Courses: `courses.md`
- News: `news.md`
- Contact: `contact.md`

## Data

- People: `_data/people.yml`
- Research: `_data/research.yml`
- Projects: `_data/projects.yml`
- Equipment: `_data/equipment.yml`
- Publications: `_data/publications.yml`
- Courses: `_data/courses.yml`
- News: `_data/news.yml`
