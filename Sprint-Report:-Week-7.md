| who     | Links                                                | Tasks                                                                                                                                              |
| ------- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tofunmi | [Repository](https://github.com/tobiloba7/StudyMate) | Separated the add items page from the study items page. When an item is added, users are redirected to the study item page.                        |
| Tobi    | [Repository](https://github.com/tobiloba7/StudyMate) | Created a completed study page. When items are checked from the study item list, they move to completed study page                                 |
| Tobi    | [Repository](https://github.com/tobiloba7/StudyMate) | Worked on the completed study page ensuring the completed items are displayed correctly per user.                                                  |
| Tofunmi | [Repository](https://github.com/tobiloba7/StudyMate) | Ensured the navigation template persists across pages, ensuring users can navigate the study items page, the add page and the completed items page |

## Challenges

- While working on the route for completed items page, Tobi noticed that items were not properly linked to each user in the database, which cause different users have items from previous logged in users in their “Completed Itmes” page, We were able to fix this by ensuring that the query to retrieve completed tasks specifically filters by the user's ID. This way, only tasks associated with the current user are displayed on the page.
- Due to the volume of the week's work, we were not able to complete the styling for the add/edit pages. We will be working on completing this week to ensure similar styling across all pages.

## Blockers

- We did not have any blockers this week.

## Plan for Next Week

- Tofunmi will complete Add and Edit Page Styling
- Tofunmi will remove the checkbox for each study items
- Tofunmi will remove the redirect feature for when items are checked and moved to completed page
- Tobi will work on ensuring we have multi-line text in Add item & Edit box to enable users write long texts
- Tobi will work on creating tags to filter study items by. Users will be able to select tags when adding study items
- Tobi will work create tests cases for the project to ensure all features work correctly
