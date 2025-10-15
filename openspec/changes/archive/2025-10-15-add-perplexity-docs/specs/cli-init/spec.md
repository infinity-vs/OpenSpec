## ADDED Requirements
### Requirement: Slash Command Configuration for Perplexity
The init command SHALL generate slash command files for Perplexity.

#### Scenario: Generating slash commands for Perplexity
- **WHEN** the user selects Perplexity during initialization
- **THEN** create `.perplexity/commands/openspec-proposal.md`, `.perplexity/commands/openspec-apply.md`, and `.plexity/commands/openspec-archive.md`
- **AND** populate each file from shared templates so command text matches other tools
- **AND** each template includes instructions for the relevant OpenSpec workflow stage