# UniBooks

**A curated library of university textbooks and study material.**
**大学教材与学习资料库。**

[简体中文](README.zh-CN.md) · **English**

---

## About

UniBooks keeps university-level textbooks and the study material built from them in
one place, so they are easy to find, cite and study from. Textbooks are grouped by
subject under `Text_Books`, while reference works live in their own collections.

Everything here is for personal study and reference.

## Collections

| Folder | Contents |
|---|---|
| [Text_Books](Text_Books/) | Textbooks, organized by subject and stored with Git LFS |
| [Lexis-WorkBank](Lexis-WorkBank/README.md) | The ODE bilingual dictionary and the Obsidian word bank generated from it |

### Text_Books

| Folder | Contents | PDF size |
|---|---|---|
| [Programming_Language](Text_Books/Programming_Language/) | *Java基础案例教程* — 黑马程序员 · 32.17 MB | 32,167,785 bytes |
| [Artificial_Intelligence](Text_Books/Artificial_Intelligence/) | *人工智能导论*（第 2 版）— 莫宏伟 · 11.08 MB | 11,076,867 bytes |
| [Network-Engineering](Text_Books/Network-Engineering/README.md) | Computer networking and computer-organization textbooks, 3 scanned PDFs | 273,645,375 bytes |

Direct links to the new textbooks:

- [Java基础案例教程 — 黑马程序员](<Text_Books/Programming_Language/Java基础案例教程-黑马程序员-9787115653840.pdf>)
- [人工智能导论（第 2 版）— 莫宏伟](<Text_Books/Artificial_Intelligence/人工智能导论(第2版)-莫宏伟-9787115 619310.pdf>)

#### Network-Engineering

Textbooks for networking and computer organization: 谢希仁's *Computer Networks* (9th
and 8th editions) and 蒋本珊's *Principles of Computer Organization* (4th edition).
See the [folder README](Text_Books/Network-Engineering/README.md) for the catalogue.

### Lexis-WorkBank

The *Oxford Dictionary of English, 3rd edition* in bilingual EN→ZH form (`.mdx` + `.mdd`),
plus a 243,119-file Markdown word bank generated from it for the Obsidian Lexis plugin.
Stored as ordinary Git objects, so none of it consumes LFS quota. See the
[folder README](Lexis-WorkBank/README.md) for the file format and how the word bank was
generated.

## Downloading

Two storage mechanisms are in use, and they behave differently:

- **`Text_Books` uses Git LFS.** A plain clone without LFS installed gives you small
  pointer files instead of PDFs. Run `git lfs install` first. The five PDFs total
  316,900,847 bytes (about 302.22 MiB, or 316.9 MB decimal). With the GitHub free tier's
  1 GB of LFS traffic per month, roughly three complete downloads exhaust the month's
  quota.
- **`Lexis-WorkBank` uses ordinary Git objects.** No LFS setup needed; it is dragged
  down with every clone.

```bash
# Full clone, including the LFS-hosted books
git lfs install
git clone https://github.com/Che-Year/UniBooks.git
cd UniBooks
git lfs pull
```

To skip the textbooks and fetch only `Lexis-WorkBank`:

```bash
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/Che-Year/UniBooks.git
```

Browsing and downloading on GitHub.com works without LFS installed — the web viewer
resolves the files.

## Copyright and disclaimer

All books in this repository are the property of their respective authors and
publishers, and the dictionary is the property of Oxford University Press. Everything is
collected here for **personal study, research and reference only**. No commercial use,
redistribution or resale is intended or permitted. If you are a rights holder and want
a file removed, please open an issue and it will be taken down promptly.

Please support the authors, publishers and dictionary makers by buying legitimate
copies.

## License

This README and the repository structure are released under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The books and the dictionary
are **not** covered by this license — see the copyright notice above.
