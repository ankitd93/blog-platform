# Requirements

Status: **in progress** (requirements analysis, Phase 1 "Design first")

## Client brief

> We want a blogging platform. People should be able to sign up, write posts, organise them into categories, and comment on each other's posts. Readers should be able to browse and search posts. It should be fast, secure, and work on web. We'll launch small, but we hope it grows.

## 1. Actors (roles)

| Role | Who | Summary |
|---|---|---|
| **Guest** | Anyone, not logged in | Browse, read and search posts; sign up; log in |
| **Member** | Registered user | Everything a guest can do, plus write posts and comment |
| **Admin** | Platform owner | Moderation and platform management |

Notes:
- **Member** is a *role*; "logged in" is a *state*. Admins are logged in too.
- **Medium-style platform:** every member can write and publish posts. There's no separate "Author" role.
- **Owner** is not a role. It's ownership of a specific item (a post or a comment). Access control is **role-based + ownership-based**.

## 2. Permission matrix

| Action | Guest | Member | Owner (of that item) | Admin |
|---|:---:|:---:|:---:|:---:|
| Read and search published posts | ✅ | ✅ | ✅ | ✅ |
| Sign up and log in | ✅ | — | — | — |
| Write a post | ❌ | ✅ | — | ✅ |
| Edit a post | ❌ | ❌ | ✅ own posts | ❌ |
| Delete (hide) a post | ❌ | ❌ | ✅ own posts | ✅ |
| Comment on a post | ❌ | ✅ | ✅ | ✅ |
| Delete a comment | ❌ | ❌ | ✅ comment author, and the owner of the post it's on | ✅ |
| Manage categories | ❌ | ❌ | ❌ | ✅ |
| Manage users (for example, block a spammer) | ❌ | ❌ | ❌ | ✅ |

## 3. Decisions

| # | Decision | Why |
|---|---|---|
| R1 | Every member can publish (Medium-style) | Open platform |
| R2 | A comment can be deleted by its author, the post owner, or an admin | Authors moderate discussions on their own posts |
| R3 | Admins can **delete or hide** posts but **never edit** them | Least privilege; authorship integrity (what's under your name, you wrote) |
| R4 | Posts are **soft-deleted** (hidden), not removed from the database | Mistakes and appeals can be reversed; nothing is lost |
| R5 | Drafts: the author saves explicitly with a **Save** button; unsaved changes are lost (no autosave in v1) | Simpler for v1; autosave can be added later (mostly a UI feature) |

## 4. Post life cycle

```mermaid
stateDiagram-v2
    [*] --> DRAFT: author saves
    DRAFT --> DRAFT: save again
    DRAFT --> PUBLISHED: publish
    PUBLISHED --> HIDDEN: author deletes / admin hides
    HIDDEN --> PUBLISHED: restore (see open question O1)
```

- `DRAFT`: visible only to its author
- `PUBLISHED`: visible to everyone
- `HIDDEN`: soft-deleted, visible to no one except admins

## 5. Open questions

| # | Question | Current thinking |
|---|---|---|
| O1 | Author-deleted and admin-hidden posts share one `HIDDEN` status. Who may restore? | **Tentative:** one `HIDDEN` status plus a `hidden_by` field (author or admin). Whoever hid it can restore it; an admin can restore anything. Revisit later. |

## 6. Still to do
- [ ] User stories (functional requirements)
- [ ] Client questions (for example: comment rules, categories per post, search scope, editing published posts)
- [ ] Non-functional requirements: what "fast", "secure" and "grows" mean as numbers
