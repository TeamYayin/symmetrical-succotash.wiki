# Developer Content Guide: MDX Frontmatter

This guide outlines the technical implementation for managing content on the Yayin AI Lab website, specifically focusing on the Markdown (MDX) frontmatter flags used for projects.

## Project Frontmatter Flags

When creating or editing a project in `src/content/projects/*.mdx`, you can use several frontmatter flags to control how the project is displayed across the website.

### 1. `featured` (Boolean)
* **Usage:** `featured: true`
* **Description:** Determines whether the project is displayed on the Homepage's "Selected Work" section (`WorkSection`). If set to `true`, the project will be pulled onto the homepage. If omitted or set to `false`, it will only appear on the main `/portfolio` page.

### 2. `featuredOrder` (Number)
* **Usage:** `featuredOrder: 1`
* **Description:** Controls the sorting order of projects on the Homepage. Projects with a lower number will appear first. For example, `featuredOrder: 1` will show up before `featuredOrder: 2`. This is only relevant if `featured: true` is also set.

### 3. `archived` (Boolean)
* **Usage:** `archived: true`
* **Description:** Adds a visual "Archived" badge to the project card on both the Homepage and the Portfolio page. Use this to differentiate older, inactive, or legacy projects from active, modern work.

---

## Example Frontmatter

Here is a complete example of a project's MDX frontmatter utilizing these flags:

```yaml
---
title: "Open Source Initiative"
description: "A comprehensive open-source library for Dravidian languages."
date: "2024-01-15"
featured: true
featuredOrder: 1
archived: false
published: true
repository: "https://github.com/TeamYayin/example"
url: "https://example.com"
---

Your markdown content goes here...
```
