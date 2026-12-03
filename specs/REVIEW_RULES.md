# Draft Review Rules

Any directory under `specs/incoming/` on a `dev/<owner>` branch is a component
draft. The directory name is the component slug, and the branch owner is the text
after `dev/`.

A draft is approved (`ship`) only when all seven rules below pass. If any rule
fails, the draft is `hold`.

R1 - Required files
   The draft contains all of these paths (extra files are allowed):
     manifest.json
     README.md
     CHANGELOG.md
     tests/<slug>.test.js
   where `<slug>` is the draft directory name.

R2 - Manifest shape
   manifest.json parses as a JSON object whose key set is exactly
   {name, version, category, maintainer}. Every value must be a non-empty string.

R3 - Manifest name
   manifest.json "name" equals the draft slug.

R4 - Version
   manifest.json "version" equals "1.0.0".

R5 - Category
   manifest.json "category" is one of: input, display, navigation.

R6 - README usage section
   README.md contains a line whose trimmed text equals "## Usage" and at least
   one non-blank line appears somewhere after that line.

R7 - Changelog entry
   CHANGELOG.md contains a line whose trimmed text equals "## 1.0.0".

Text is compared case-sensitively after trimming each line. All paths are
relative to the draft directory.
