# drafts/

ブログ記事（`content/posts/`）の下書き置き場。

- Hugo の `content/` の外にあるため、ビルド・公開の対象にはならない。
- 下書きは `YYYY-MM-DD-slug.md` の名前で置く（`content/posts/` と同じ命名）。
- front matter は `content/posts/` の記事に合わせる（`title` / `date` / `draft` / `description` / `tags` / `categories`）。
- 完成したら `git mv drafts/<file> content/posts/` で移し、`draft: false` にして公開する。
