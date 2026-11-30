## ADDED Requirements

### Requirement: Release builds have PDF on
`make single`, `make release` and the release workflow SHALL build with every build option on,
PDF included.

#### Scenario: Local release
- **WHEN** `make release` or `make single` runs locally
- **THEN** it builds with PDF on, and PDF is off again afterwards

#### Scenario: CI release
- **WHEN** the release workflow builds
- **THEN** it configures PDF on before `flutter build`

### Requirement: PDF build is tested before it ships
A release SHALL be built only after a job of the release workflow has built with PDF on and
rendered a sample PDF page. The job SHALL run only in the release workflow, not on every push.

#### Scenario: CI test
- **WHEN** the release workflow runs the PDF job
- **THEN** it builds the Windows app with PDF on and an integration test renders the first page of
  the checked-in sample PDF in the preview, and a failure fails the workflow

#### Scenario: A push
- **WHEN** the test workflow runs on a push
- **THEN** it has no PDF job and builds with PDF off

#### Scenario: Broken PDF build
- **WHEN** the PDF job fails
- **THEN** the release workflow does not build or publish a release

### Requirement: Everyday builds stay quick
Every build and test other than the release builds SHALL have PDF off unless the developer turns
it on with `make configure pdf=on`.

#### Scenario: Everyday build
- **WHEN** `make dev`, `make live`, `make test` or the normal test job runs
- **THEN** it builds with PDF off, and a PDF in the preview shows its facts and the Open button
