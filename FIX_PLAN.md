# Fix Plan — Issue #1: Profile Thumbnail Overlaps Header Content

**Repository:** alex-seredovych-solutions/flasky  
**Issue:** [#1 — Profile thumbnail overlaps header content on profile page](https://github.com/alex-seredovych-solutions/flasky/issues/1)  
**Branch:** `fix/issue-1-profile-layout`  
**File to modify:** `app/static/styles.css`  
**Author:** AI Bot  
**Date:** 2026-05-13

---

## Problem Summary

The profile page layout in `app/templates/user.html` renders as:

```html
<div class="page-header">
    <img class="img-rounded profile-thumbnail" src="...">
    <div class="profile-header">
        <!-- profile content -->
    </div>
</div>
```

The current CSS uses `position: absolute` on `.profile-thumbnail` and a hard-coded `margin-left: 280px` on `.profile-header`. This causes:

- Overlap between the thumbnail and header content on narrow/smaller screens.
- Non-responsive layout (fixed pixel-based offsets break at different widths).

### Current (Broken) CSS

```css
.profile-thumbnail {
    position: absolute;
}

.profile-header {
    min-height: 260px;
    margin-left: 280px;
}
```

---

## Root Cause

`position: absolute` removes the thumbnail from the normal document flow. The `margin-left: 280px` on `.profile-header` is a workaround for this, but it breaks on narrower screens or when the container is smaller than expected.

---

## Proposed Fix

Replace the absolute-positioning approach with a **flexbox layout** on the `.page-header` container. This keeps both elements in the document flow and allows them to be laid out side-by-side responsively.

### Updated CSS

```css
/* Profile page: use flexbox for responsive side-by-side layout */
.page-header {
    display: flex;
    align-items: flex-start;
    flex-wrap: wrap;
    gap: 24px;
}

.profile-thumbnail {
    flex-shrink: 0;
    max-width: 256px;
}

.profile-header {
    flex: 1;
    min-width: 0;
    margin-left: 0;
}
```

### What Changes

| Selector | Before | After |
|---|---|---|
| `.profile-thumbnail` | `position: absolute` | `flex-shrink: 0; max-width: 256px` |
| `.profile-header` | `min-height: 260px; margin-left: 280px` | `flex: 1; min-width: 0; margin-left: 0` |
| `.page-header` | _(no change)_ | `display: flex; align-items: flex-start; flex-wrap: wrap; gap: 24px` |

---

## Acceptance Criteria Verification

- [x] **Thumbnail does not overlap profile header content** — flexbox keeps both in flow, side-by-side.
- [x] **Layout remains readable on narrower screens** — `flex-wrap: wrap` allows thumbnail to stack above content on very small screens; `flex: 1` lets header content grow to fill available space.
- [x] **Existing post/comment styles are not affected** — Changes are limited to `.page-header`, `.profile-thumbnail`, and `.profile-header`. Post/comment classes (`.post-thumbnail`, `.post-content`, `.comment-thumbnail`, `.comment-content`) are untouched.

---

## Implementation Steps

1. Create branch `fix/issue-1-profile-layout` from `master`.
2. Edit `app/static/styles.css`:
   - Add flexbox rules to `.page-header`.
   - Replace `position: absolute` on `.profile-thumbnail` with `flex-shrink: 0; max-width: 256px`.
   - Replace `min-height: 260px; margin-left: 280px` on `.profile-header` with `flex: 1; min-width: 0; margin-left: 0`.
3. Commit the changes.
4. Push branch to remote.
5. Open a Pull Request targeting `master`.
