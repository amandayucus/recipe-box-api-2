# Security baseline — 2026-12-08
- Anonymous `GET /recipes` returns all recipes, including ones where `is_public: false` (e.g. "Secret family hot sauce").
- Anonymous `PATCH /recipes/2` can change stored recipe data (title/ingredients/instructions) and the change is visible to all clients.
- Anonymous `DELETE /recipes/1` removes a recipe entirely; it no longer appears in `GET /recipes`.
