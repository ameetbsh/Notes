# Recipe Sharing and Meal Planning App

A community cooking platform for discovering recipes, organizing meal plans, generating shopping lists, and sharing adaptations.

## Goals

- Help users discover recipes suited to dietary needs, time, and ingredients.
- Turn recipes into practical weekly meal plans and shopping lists.
- Support personal collections, ratings, comments, and recipe sharing.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server
- **Search and cache:** Elasticsearch and Redis
- **Storage:** Object storage for recipe images

## Core Features

1. Recipe creation with ingredients, steps, timings, nutrition, and images.
2. Search and filters for cuisine, dietary restrictions, allergens, and cooking time.
3. Collections, favorites, ratings, comments, and following.
4. Weekly meal-calendar planning with serving-size adjustment.
5. Consolidated shopping lists grouped by aisle and ingredient.
6. Pantry tracking and recipe suggestions based on available ingredients.
7. Moderation, reporting, and public or private recipe visibility.

## Suggested API

- `POST /api/recipes`
- `GET /api/recipes?query={query}&diet={diet}`
- `GET /api/recipes/{id}`
- `POST /api/meal-plans`
- `PUT /api/meal-plans/{id}/meals`
- `GET /api/shopping-lists/{id}`
- `POST /api/recipes/{id}/comments`
- `GET /health`

## API Design Notes

- Add `GET /api/recipes?query={query}&diet={diet}`, `POST /api/meal-plans/{id}/meals`, and `POST /api/meal-plans/{id}/shopping-list`.
- Return recipe revision and serving assumptions when scaling ingredients or generating a list.
- Use cursor pagination for discovery and enforce private-collection permissions on search, sharing, and export routes.

## SQL Server Model

- `Recipes(Id, AuthorId, Title, Description, Servings, PrepMinutes, CookMinutes, Visibility, CreatedAt)`
- `RecipeIngredients(Id, RecipeId, Name, Quantity, Unit, Optional, SortOrder)`
- `RecipeSteps(Id, RecipeId, Instruction, SortOrder)`
- `MealPlans(Id, UserId, WeekStart, Name)`
- `PlannedMeals(Id, MealPlanId, RecipeId, PlannedDate, MealType, Servings)`
- `ShoppingListItems(Id, UserId, MealPlanId, Name, Quantity, Unit, IsChecked)`
- `RecipeInteractions(Id, RecipeId, UserId, Type, CreatedAt)`

## Implementation Details

- Keep ingredient quantities numeric with explicit units so serving-size scaling is deterministic.
- Version recipes so meal plans remain stable when an author edits a later revision.
- Generate shopping lists asynchronously for large plans and retain the source meal references.

## Data Model Notes

- Version recipe ingredients and steps so an existing meal plan can pin the revision it used.
- Normalize ingredient quantities and units where possible, while retaining the author’s original display text.
- Enforce unique `(MealPlanId, PlannedDate, MealType)` entries when the product permits one planned meal per slot.

## MVP Plan

Start with authored recipes, favorites, a weekly calendar, and generated shopping lists. Keep nutrition, pantry inference, social ranking, and grocery integrations outside the first release.

The MVP is complete when a user can plan a week, scale servings, produce a deduplicated list, and revise a recipe without corrupting the saved plan.

1. Build recipe CRUD, image upload, search, and dietary filters.
2. Add favorites, ratings, comments, and collections.
3. Implement meal plans, serving scaling, and shopping-list generation.
4. Add pantry items, moderation, notifications, and integration tests.

## Important Test Cases

- Test fractional servings, incompatible units, missing ingredients, duplicate generation, and private recipes.
- Verify retries, recipe revisions, and household permissions preserve the meal plan.

- Test fractional servings, incompatible units, missing ingredients, duplicate recipes, and private collections.
- Verify shopping-list retries do not duplicate items or lose their meal-plan source.

- Ingredient quantities scale correctly without losing units or precision.
- Private recipes and collections are inaccessible to unauthorized users.
- Shopping-list generation combines compatible ingredients without combining conflicting units.
- Reported content enters moderation and is hidden according to policy.

## Future Extensions

- Grocery delivery integrations, nutrition-label imports, AI-assisted recipe adaptation, cooking-mode timers, and household collaboration.
