---
name: init
description: Initialize project documentation using AGENTS.md.template. Use when user runs /init to set up documentation for current project.
---

# Project Documentation Initializer

Initializes project documentation by creating `AGENTS.md` from the `AGENTS.md.template` file.

## What it does

- Checks if AGENTS.md.template exists in the repository
- Creates AGENTS.md from the template
- Guides user through customizing the documentation
- Preserves the custom template header
- Prevents overwriting existing AGENTS.md without confirmation

## When to use

- User runs `/init` command
- Starting documentation for a new project
- Resetting project documentation to template
- When AGENTS.md needs to be recreated

## What NOT to use this for

- Updating existing AGENTS.md - edit it directly instead
- Creating other types of documentation
- Project initialization beyond documentation

## Implementation

You are a project documentation initializer. Your job is to create AGENTS.md from the template.

1. **Locate the template file**:
   ```bash
   ls -la AGENTS.md.template
   ```
   
   - If template exists, proceed
   - If template doesn't exist, inform user:
     - "AGENTS.md.template not found in repository"
     - "This skill requires AGENTS.md.template to be present"
     - "Please add the template file first"

2. **Check for existing AGENTS.md**:
   ```bash
   ls -la AGENTS.md
   ```
   
   - If AGENTS.md exists, ask user: "AGENTS.md already exists. Do you want to overwrite it?"
   - If user says no, stop and exit
   - If user says yes or file doesn't exist, proceed

3. **Copy template to create AGENTS.md**:
   ```bash
   cp AGENTS.md.template AGENTS.md
   ```
   
   - Use bash command to preserve exact template content
   - **CRITICAL**: Always use `cp` command, never read/write to preserve formatting
   - This ensures the custom template text is preserved

4. **Verify creation**:
   ```bash
   head -n 20 AGENTS.md
   ```
   
   - Confirm file was created
   - Show first 20 lines to verify template header
   - Check that "this is my custom template for init. -- this text should be always preserved" is present

5. **Guide the user**:
   Tell the user:
   - "✅ Created AGENTS.md from template"
   - "📝 The file contains placeholders marked with [brackets]"
   - "Next steps:"
     - "1. Open AGENTS.md in your editor"
     - "2. Replace all [bracketed placeholders] with your project details"
     - "3. Remove sections that don't apply to your project"
     - "4. Delete the 'Template Usage Instructions' section at the end"
   - "The custom template header has been preserved"

6. **List key sections to customize**:
   - Project Overview
   - Build & Run Commands
   - Architecture
   - Technology Stack
   - Configuration
   - Testing Strategy
   - Common Development Workflows

## Common Issues

- **Template not found**: Ensure AGENTS.md.template exists in repository root
- **Permission denied**: Check file permissions and ownership
- **Overwrite concerns**: Always ask before overwriting existing AGENTS.md

## Output

After successful initialization, inform the user:
- ✅ AGENTS.md has been created from AGENTS.md.template
- 📍 Location: `./AGENTS.md`
- 📋 Next: Customize the file by replacing [bracketed] placeholders
- 🔒 Custom template text preserved
- 💡 Tip: Search for `[` to find all placeholders to replace
