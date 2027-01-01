# Project

Concise study notes for Microsoft's **SC-100** exam, kept as an Obsidian vault and published on GitHub.

- **Goal:** pass the exam. The public knowledge base comes second.
- **Reader:** has studied AZ-500. Skip basic Azure security, and focus on **architecture decisions**: which service, why, and why not the other one.
- Not tutorials, not textbook explanations.

---

# Writing Style

- **Plain, simple English.** Short sentences. Explain a hard word the first time it appears.
- Bullets and tables, no long paragraphs, no marketing language, no copied Microsoft Learn text.
- One topic per file.
- Small Mermaid diagrams where an order or a choice is hard to picture.

---

# Structure of a Note

**Top box (required, directly under the title).** A one-look review: two to five points, then the trap.

```
> [!IMPORTANT]
> - **The one idea to remember.**
> - **This → that** choice.
> - **Exam trap:** the mistake people make, and the right answer.
```

Index pages, case studies and templates don't need one. Use `> [!TIP]` for a plain summary under a hard section.

**Sections:** Purpose (one sentence) · Why Architects Choose It · When to Use · When NOT to Use · Exam Tips · AZ-500 Overlap · What's New in SC-100 · Common Exam Confusion · Keywords · Related Services · References.

- Leave out a section that has nothing to add.
- When two services solve similar problems, add a **comparison table**.
- When a task has steps, give the **order** and a memory hook, and add it to [[Order Questions Cheat Sheet]].

---

# Links

- Internal links are always wiki links: `[[Conditional Access]]`. A link to a missing page is fine.
- Link every service you mention. Each note needs at least 3 links in and 3 links out. When you add a note, link back to it from related notes.
- **Aliases:** in a table, escape the pipe: `[[Note\|Alias]]`. Outside a table, never escape it: `[[Note|Alias]]`.
- **Images:** standard Markdown with a relative path and `%20` for spaces. Never `![[image.png]]`, because GitHub doesn't render it.

```
![Alt text](../Images/Pasted%20image%2020260802142723.png)
```

---

# Accuracy

- Check facts on **Microsoft Learn** (GitHub Docs for GitHub) before writing them. Use Microsoft's current names, and keep the old name if questions still use it.
- Never invent guidance.
- Can't confirm something? Add a `## Verification Flag` section after References and `status: needs-verification` in the frontmatter. Remove **both** once it's checked.
- A fact that was wrong goes into [[Corrected Facts]].

---

# Exam Rules and Privacy

- **Never record real exam questions.** The candidate agreement forbids it. Write the concept, or an original question.
- **No exam scores, results or personal details.** The repository is public.

---

# When You Change Something

1. **Search first.** Update the existing note instead of creating a duplicate.
2. **New service note:** add one line to `Cheat Sheets/services.md`, a row to `Cheat Sheets/Services and Cost.md`, and a link on the matching index page.
3. **New decision:** add it to `Cheat Sheets/Architecture Decisions.md`.
4. **Every push to GitHub:** add an entry to `What's New.md` in the **same commit**.

**Rules for `What's New.md`:** newest first, one `## YYYY-MM-DD` heading per day (add to it if it exists), an **Added** and an **Updated** list, one line per note with a wiki link and what changed. Skip mobile sync commits and `.obsidian/` changes.
