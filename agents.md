# Agent Instructions

## Repository overview

- `Assessment1.py` is a small introductory Python script.
- `comp-exhibits.csv` contains exhibit catalog data used for the assessment.
- This is a small, dependency-free Python repository. Do not assume a framework or package manager is configured.

## Working practices

- Preserve the existing purpose and behavior of assessment code.
- Make focused changes; avoid unrelated rewrites or cleanup.
- Follow existing Python style in `Assessment1.py`.
- Do not modify `comp-exhibits.csv` unless the task explicitly requires data changes.
- Treat CSV values as source data: preserve the header and CSV escaping unless updating it intentionally.
- Do not add external dependencies unless explicitly requested.
- never edit, skip or delete a test to make it pass. If a test looks wrong, stop and tell me.
- when testing 95% of tests must pass for it to the testing to be considered succesful
- /goal all tests pass or stop after 20 turns

## Validation

- Run the relevant Python script after changes:

  ```sh
  python3 Assessment1.py
  ```

- For CSV-related changes, validate that the file remains readable and includes the expected header.
- Use the smallest available test or validation command before the broader repository.
