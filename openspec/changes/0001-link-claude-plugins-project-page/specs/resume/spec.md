## ADDED Requirements

### Requirement: claude-plugins links to its project page

The claude-plugins entry of the resume SHALL link to its project page on the site, in the resume's language.

#### Scenario: English resume

- **WHEN** a reader opens the claude-plugins link on `/resume/`
- **THEN** it leads to `/projects/claude-plugins/`, relative to the site

#### Scenario: English PDF

- **WHEN** a reader opens the claude-plugins link in the English PDF
- **THEN** it leads to `https://rlemaitre.com/projects/claude-plugins/`

#### Scenario: French resume

- **WHEN** a reader opens the claude-plugins link on `/fr/resume/`
- **THEN** it leads to `/fr/projects/claude-plugins/`, relative to the site

#### Scenario: French PDF

- **WHEN** a reader opens the claude-plugins link in the French PDF
- **THEN** it leads to `https://rlemaitre.com/fr/projects/claude-plugins/`

#### Scenario: Project page

- **WHEN** a reader opens `/projects/`
- **THEN** claude-plugins is listed first, and its page links to `https://github.com/rlemaitre/claude-plugins`
