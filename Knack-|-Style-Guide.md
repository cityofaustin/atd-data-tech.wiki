TODO:
- Banner Image
- Colors
- Icons
- Layout
- Page naming conventions
- Page url conventions

## Field Naming Conventions

Follow these guidelines when naming fields:

- Avoid special characters and double spaces unless absolutely necessary

- Use `Title Case` for fields that will be exposed to end-users in the app.

- Use `UPPERCASE_SNAKE_CASE` for fields that are not exposed to the user. Err on the side of longer names that describe functionality, and the field function should proceed it's description. Examples: `COUNT_TASKS_COMPLETED`, `SUM_ATTACHMENTS`.

- Use the (default) `lower_case_object_name` for connection fields, unless they are directly exposed to the user, in which case, use `Title Case`.

- Field names should not be renamed in a production application without following a change management process. This is critically important if the application has been integrated with external systems.

## Object Naming Conventions

- Knack objects should be named using `lower_case_snake_case`. No exceptions.

- In the Builder, Knack objects should be ordered alphabetically

- Renaming objects should follow a change management process, however renaming objects will not break API integrations.

- In the ATD Forms app, prepend objects with the acronym for the program or division that owns them and the word `PROGRAM` or `DIVISION`, e.g. HR_DIVISION_awards_and_recognition_nominations