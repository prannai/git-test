# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a small Python scratch/practice repository with no build system, package manager, dependencies, or test framework. Each file is a standalone Python script.

- `Binary-tree.py` — LeetCode-style binary tree utilities: serialize a tree to a string (`treeNodeToString`), deserialize a level-order string like `[1,2,3,null,4]` into a tree (`stringToTreeNode`), and print a tree visually (`prettyPrintTree`). Its `main()` reads tree strings from stdin, one per line. Note: it references a `TreeNode` class that is only present as a comment (the LeetCode-provided definition), and `main()` uses the Python 2 `lines.next()` idiom, so the script does not run end-to-end as-is under Python 3.
- `test.py` — trivial scratch script.

## Running Code

There are no build, lint, or test commands configured. Run scripts directly:

```bash
python3 test.py
python3 Binary-tree.py   # expects tree strings on stdin, e.g. echo "[1,2,3]" | python3 Binary-tree.py
```

Note the `Binary-tree.py` filename contains a hyphen, so it cannot be imported as a module by that name.
