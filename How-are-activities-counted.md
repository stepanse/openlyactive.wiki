This describes how we count each type of activity.

# Self-reporting

Each and every activity can have a record added by the user themselves. If we know that the activity is self-reported, it will be displayed with a warning that this activity was self-reported

# Project reporting

Quite a few activities do not have any automatically verifiable proofs. In the future, these activities could be reported by maintainers of the project in which the activity originated. However, currently, I haven't come up with a way to do this.

# Automated (using APIs) reporting

- Coding
  - Commits will be fetched from the API of the relevant platform (GitHub/GitLab/SourceHut/self-hosted)
- Translating
  - Translations added by the contributor will be fetched from the API of the relevant platform (Weblate/...)