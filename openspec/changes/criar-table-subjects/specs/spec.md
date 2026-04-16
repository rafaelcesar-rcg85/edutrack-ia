# Technical Specification: Subject Table

## Overview
This specification details the structure for the `subject` database table inside the Xano workspace. It handles storing classes/subjects information specific to a given user.

## Schema Definition
The table must implement the following fields:
- `id` (integer, auto-increment, primary key)
- `created_at` (timestamp, default: now, hidden/private)
- `name` (text, filtered with trim)
- `teacher` (text, filtered with trim)
- `hours` (integer, minimum constraint: 0)
- `user_id` (integer, Foreign Key to the `user` table index)

## Constraints & Indexes
- Primary Index: `id`
- B-Tree Index: `user_id` (ascending order for efficient queries by user)

## File Destination
Target implementation file: `tables/789097_subject.xs` (already created previously).
