# Change: Create Subjects Table

## Why:
To support the management of academic subjects in the platform. This change introduces the necessary data structure to store subject information and establish a relationship with the authenticated user account.

## What:
- Create a new Xano table named `subject`.
- Define fields for id, name, teacher, hours, and user_id.
- Establish user_id as a foreign key pointing to the Xano authentication user table `user`.

## Impact:
- Enables the backend to handle subject records.
- Allows the frontend to link subjects to specific teachers and track total hours for a user.
