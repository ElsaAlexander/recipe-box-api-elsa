## 2026-12-05 – Anonymous access baseline

- GET /recipes → 200 OK, returns all recipes including `is_public: false` items.
- POST /recipes → 201 Created, anonymous requester can create new recipes.
- PATCH /recipes/4 → 200 OK, anonymous requester can modify existing recipe.
- DELETE /recipes/4 → 204 No Content, anonymous requester can delete recipes.