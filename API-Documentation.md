# API Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users
* An unregistered and unauthorized user can create an account, and then edit or delete that account.
  * `POST /api/users`
  * `PUT /api/users/:id`
  * `DELETE /api/users/:id`

* A registered but unauthorized user may log in.  A logged in user may log out.
  * `POST /api/sesssion`
  * `POST /api/users`
  * `DELETE /api/session

## Meal Plans
* A registered and authorized user will see all currently created meal plans, can create a meal plan, and then edit or delete that meal plan
  * `GET /api/meal_plans`
  * `POST /api/meal_plans`
  * `PUT /api/meal_plans/:id`
  * `DELETE /api/meal_plans/:id`

## Daily Schedules
* A registered and authorized user will see all currently created daily schedules once a meal plan has been selected, can create a new daily schedule, and then edit or delete that daily schedule
  * `GET /api/meal_plans/daily_schedules`
  * `POST /api/meal_plans/daily_schedules`
  * `PUT /api/meal_plans/:id/daily_schedules/:id`
  * `DELETE /api/meal_plans/:id/daily_schedules/:id`
