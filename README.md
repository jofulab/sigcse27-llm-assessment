<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/feedbackloop-logo-dark.svg">
    <img src="docs/assets/feedbackloop-logo.svg" alt="Closing the Feedback Loop" width="420">
  </picture>
</p>

<p align="center">Prompts, settings and survey from a 14-week deployment of LLM-driven assessment</p>

<p align="center">
  <a href="https://doi.org/10.1145/3857222.3860204">Paper</a> ·
  <a href="#citation">Citation</a>
</p>

This repository contains the supplementary material for our paper:

> **Closing the Feedback Loop: Lessons from a 14-Week Deployment of LLM-Driven Assessment**<br>
> Jonathan Fürst, Gerome Laurin Meyer, Yi Zhang, Philip Breuer<br>
> *Proceedings of the 58th ACM Technical Symposium on Computer Science Education V.1 (SIGCSE TS 2027)*

The material documents the system deployed in a 14-week undergraduate database course (autumn semester 2025/26).

## Contents

| Path | What it contains |
|---|---|
| `prompts/01_topic_extraction.md` | Prompt that turns the OCR'd course slides into topics and learning objectives |
| `prompts/02_question_generation.md` | Prompt that generates questions for given Bloom's taxonomy levels |
| `prompts/03_rubric_and_examples.md` | Prompt that generates the rubric and example graded answers for each question |
| `prompts/04_grading.md` | Grading prompt used for all student answers (`grading-2`) |
| `config/models_and_settings.md` | Models, sampling parameters, provider options, and grading assignment |
| `survey/survey_instrument.md` | End-of-semester student survey (German original with English translation) |

Prompts are reproduced verbatim from the deployed application. Template variables are shown as `${...}`.

## Pipeline overview

1. **OCR.** Mistral OCR converts the course slide PDFs into Markdown ("sources").
2. **Topic extraction** (`01`). An LLM groups the source elements into topics, each with learning objectives.
3. **Question generation** (`02`). For each topic, an LLM writes questions at the requested Bloom's levels. Each question references the source elements it is grounded in.
4. **Rubric and examples** (`03`). For each question, an LLM writes a rubric and example graded answers.
5. **Human review.** The instructor approved or rejected every question before release.
6. **Grading** (`04`). Every student answer is graded by an LLM. The model and prompt variant are sampled at random (see `config/`).

## Not included

Student answers, gradings, expert annotations, and generated questions are not part of this release.

## Citation

If this repository is useful for your work, we would appreciate it if you cited our paper:

```bibtex
@inproceedings{fuerst2027closing,
  author    = {F{\"u}rst, Jonathan and Meyer, Gerome Laurin and Zhang, Yi and Breuer, Philip},
  title     = {Closing the Feedback Loop: Lessons from a 14-Week Deployment of LLM-Driven Assessment},
  booktitle = {Proceedings of the 58th ACM Technical Symposium on Computer Science Education V.1},
  series    = {SIGCSE TS 2027},
  year      = {2027},
  month     = feb,
  location  = {Sacramento, CA, USA},
  publisher = {Association for Computing Machinery},
  address   = {New York, NY, USA},
  isbn      = {979-8-4007-3075-7},
  doi       = {10.1145/3857222.3860204},
  url       = {https://doi.org/10.1145/3857222.3860204},
  numpages  = {7}
}
```

ACM reference format:

> Jonathan Fürst, Gerome Laurin Meyer, Yi Zhang, and Philip Breuer. 2027. Closing the Feedback Loop: Lessons from a
> 14-Week Deployment of LLM-Driven Assessment. In *Proceedings of the 58th ACM Technical Symposium on Computer Science
> Education V.1 (SIGCSE TS 2027), February 17–20, 2027, Sacramento, CA, USA.* ACM, New York, NY, USA, 7 pages.
> https://doi.org/10.1145/3857222.3860204

## Contact

Jonathan Fürst, jonathan.fuerst@zhaw.ch
