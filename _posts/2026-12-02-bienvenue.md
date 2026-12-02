---
layout: post
title: "First post"
date: 2026-12-02
tags: [meta]
---

This blog documents technical problems and their solutions. Posts are written in Markdown and published through GitHub.

## Publishing

Each post is a Markdown file in `_posts/`. Naming convention:

```
YYYY-MM-DD-title.md
```

Front matter:

```yaml
---
layout: post
title: "Title"
date: 2026-12-02
tags: [python, devops]
---
```

Code blocks are syntax-highlighted automatically:

```python
def main():
    print("running")
```

Push to `main`. The site rebuilds.
