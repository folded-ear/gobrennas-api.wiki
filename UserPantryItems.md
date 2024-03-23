# User Pantry Items

## First

* add optional plural name to data model; missing means "add an 's'"
* add alias collection to data model w/ unique key
    * name and plural name should be aliases, for one-stop query-by-name, but filtered out when showing the aliases to a
      human
* add flag for "stocked" items, which should always be auto-acquired when planned (e.g., water)
* update `IngredientService`'s querying to use the aliases
    * still need recipes-by-name, of course
* GraphQL queries/mutations for administration (developer-only)
    * list of items
        * filter by name/alias/label
        * order by name, use count, first use
        * client or server?
    * set name/plural name
        * old names should be auto-added to aliases
    * add/remove aliases
    * add/remove labels
    * combine items
        * restate all recipes
        * combine alias collections
* admin UI (developer-only)
    * it only need _work_, not be good

## Then

* clean up pantry items
* use a "seed item" label in the admin to identify pantry items which will be part of the seed items
* create a seed user, in some fashion we can impersonate-ish

## Later

This part is still fairly nebulous...

* new `UserPantryItem` for all user-specific stuff
* populate the seed user w/ the seed
* update the graphql resolvers to operate "through the user lens"
    * administrative GraphQL fields
    * `IngredientService`'s querying
* tune the seed (as the seed user), if needed
* hook user creation to duplicate the seed from the seed user
* seed existing users from the seed user
* add additional per-user records for each user's in-use pantry items
* remove developer-only admin restriction

## Finally

* user's first use of item known to another user should suggest copying aliases/labels
