# Rails CRUD API Template

## Overview

This is a minimal Ruby on Rails API that:
* has basic CRUD operations, 
* RESTful API design, 
* it creates and retrieves messages,
* and adds validation on required fields.


---

## Setup

```bash id="q8m1xv"
bundle install
rails db:create
rails db:migrate
rails server
```

---

## Testing

```bash id="t4k9lz"
```

---

## Linting

```bash id="w2p7qa"
bundle exec rubocop
```

---

## Example Endpoints (practice targets)

* POST /users
* GET /users/:id
* PATCH /users/:id
* DELETE /users/:id
* GET /users?status=active (filtering)

---

## Notes

This project is intentionally minimal. 
Features addition incrementally to focus on understanding core backend patterns rather than framework complexity.
