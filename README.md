# Holidays 2026 family gift list

A small one-page site where a family shares gift ideas and checks off what has been bought,
without the recipient seeing it.

- `index.html` is the whole site. It is hosted with GitHub Pages.
- All names, gift ideas and sign-in codes live in a Supabase database, not in this repository.
- The page only calls database functions. Those functions check each person's code and decide
  what that person is allowed to see, so purchases and surprise ideas never reach the recipient's device.

The database setup script is kept private because it contains the family's sign-in codes.
