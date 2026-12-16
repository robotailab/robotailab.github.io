# Robotics & A.I. Lab. (Jekyll + Bootstrap)

Jekyll lab website using Bootstrap styling. Home and People are available in English and Korean.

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

Edit `/_data/publications.yml` to update the Publications page. This file is the single source of truth.

## Courses (YAML)

Edit `/_data/courses.yml` to update the Courses page. This file is the single source of truth.

## Research (YAML)

Edit `/_data/research.yml` to update the Research page. This file is the single source of truth.

## Pages

- Home: `index.md`, `ko/index.md`
- People: `people.md`, `people/`, `ko/people.md`, `ko/people/`
- Research: `research.md`
- Publications: `publications.md`
- Courses: `courses.md`
- News: `news.md`
- Contact: `contact.md`

## Data

- People: `_data/people.yml`
- Research: `_data/research.yml`
- Publications: `_data/publications.yml`
- Courses: `_data/courses.yml`
- News: `_data/news.yml`
