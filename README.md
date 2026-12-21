# Student Enrollment Form

A single-page web form that adds and updates student records in a JsonPowerDB database.

## Table of contents

- [Description](#description)
- [Benefits of using JsonPowerDB](#benefits-of-using-jsonpowerdb)
- [Features](#features)
- [Tech stack](#tech-stack)
- [How to run](#how-to-run)
- [How to use](#how-to-use)
- [Release history](#release-history)

## Description

This micro project stores student details in the `STUDENT-TABLE` relation of the `SCHOOL-DB` database.

| Field | Note |
|---|---|
| Roll-No | Primary key |
| Full-Name | Required |
| Class | Required |
| Birth-Date | Required, not in the future |
| Address | Required |
| Enrollment-Date | Required, after Birth-Date |

## Benefits of using JsonPowerDB

- It is used through a simple REST API, so no separate back-end code is needed here.
- It is schema-free: the relation is created when the first record is saved.
- Data is stored and returned in JSON, which JavaScript handles easily.
- It is lightweight and quick to set up.

## Features

- Looks up the Roll No to decide between Save and Update
- Locks the primary key after the lookup
- Checks for empty fields and invalid dates
- Reset button to clear the form

## Tech stack

HTML, CSS, JavaScript, Bootstrap 3.4.1, jQuery 3.5.1, JsonPowerDB (`jpdb-commons.js` 0.0.3)

## How to run

1. Clone or download this repository.
2. In `index.html`, set `TOKEN` to your own JsonPowerDB token.
3. Open `index.html` in a browser with an internet connection.

## How to use

1. Enter a Roll No and press Tab or Enter.
2. For a new Roll No, fill in the form and click **Save**.
3. For an existing Roll No, edit the details and click **Update**.
4. Click **Reset** to clear the form.

## Release history

- **1.0** - First version with Save, Update and Reset.