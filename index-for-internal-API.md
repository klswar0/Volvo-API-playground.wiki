# Playground internal Index

Quick links to every section of the **internal Documentation**.

## Overview

- [Errors](#errors)

---

- [`GET /internal/APIKey`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internalapikey) — Generate API Key
- [`POST /internal/addCar`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#post-internaladdcar) — Add Car
- [`POST /internal/update`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#post-internalupdate) — Update Car
- [`POST /internal/updates`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#post-internalupdates) — Update Multiple Car Attributes
- [`DELETE /internal/delCar`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#delete-internaldelcar) — Delete Car
- [`WebSocket /internal/status/ws`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#websocket-internalstatusws) — Live Vehicle Status
- [`GET /internal/status`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internalstatus) — Vehicle Status
- [`GET /internal`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internal) — Internal API Information
- [`GET /internal/oauth2`](#get-internaloauth2) — OAuth2 Information
- [`POST /internal/oauth2/activate`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#post-internaloauth2activate) — Activate OAuth2
- [`POST /internal/oauth2/deactivate`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#post-internaloauth2deactivate) — Deactivate OAuth2
- [`POST /internal/oauth2/regenerate`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#post-internaloauth2regenerate) — Regenerate OAuth2 Tokens
- [`POST /internal/oauth2/expire`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#post-internaloauth2expire) — Expire OAuth2 Tokens
- [`POST /internal/scopes`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#post-internalscopes) — Set or Disable Scopes
- [`POST /internal/snapshot`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#post-internalsnapshot) — Save or Load Snapshot
- [`POST /internal/scenario`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#post-internalscenario) — Load Scenario
- [`POST /as/authorization.internal`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#post-asauthorizationinternal) — Internal OAuth2 Authorization
- [`GET /internal/test`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internaltest) — Test OAuth2 Authorization

---

## Playground Pages

- [`PAGE /`](#page-) — Landing Page
- [`PAGE /internal/welcome`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#welcome-and-documentation-endpoints) — Main Dashboard
- [`PAGE /internal/terminal`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#page-internalterminal) — WebSocket Terminal
- [`GET /internal/dashboard`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internaldashboard) — Dashboard
- [`GET /internal/dashboard/car`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internaldashboardcar) — Vehicle Dashboard
- [`GET /internal/dashboard/car/{section}`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internaldashboardcarsection) — Dashboard Section
- [`GET /internal/dashboard/car/iframe`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internaldashboardcariframe) — Vehicle Iframe
- [`GET /internal/dashboard/car/iframe/images`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internaldashboardcariframeimages) — Vehicle Iframe Image
- [`GET /internal/dashboard/redirect`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internaldashboardredirect) — Dashboard Redirect
- [`POST /internal/dashboard/update`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#post-internaldashboardupdate) — Update from Dashboard
- [`WebSocket /internal/dashboard/ws`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#websocket-internaldashboardws) — Dashboard Updates
- [`WebSocket /internal/dashboard/ws/Iframe`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#websocket-internaldashboardwsiFrame) — Iframe Updates
- [`WebSocket /internal/dashboard/ws/v2`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#websocket-internaldashboardwsv2) — Dashboard Updates v2
- [`GET /internal/dashboard/OAuth2settings`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internaldashboardoauth2settings) — OAuth2 Settings
- [`POST /internal/dashboard/OAuth2change`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#post-internaldashboardoauth2change) — Change OAuth2 Settings
- [`GET /internal/dashboard/loading`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internaldashboardloading) — Load Scenarios
- [`GET /internal/dashboard/snapshots`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internaldashboardsnapshots) — List Snapshots
- [`GET /internal/dashboard/snapshots/command`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internaldashboardsnapshotscommand) — Snapshot Command
- [`GET /internal/dashboard/scopes`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internaldashboardscopes) — Dashboard Scopes
- [`POST /internal/dashboard/scopes/update`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#post-internaldashboardscopesupdate) — Update Dashboard Scopes
- [`POST /internal/dashboard/NewCar`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#post-internaldashboardnewcar) — Add Car from Dashboard
- [`DELETE /internal/dashboard/delCar`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#delete-internaldashboarddelcar) — Delete Car from Dashboard
- [`GET /internal/welcome/Check`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internalwelcomecheck) — Check API Key
- [`GET /internal/welcome/APIKey`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internalwelcomeapikey) — Generate API Key
- [`GET /internal/style.css`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internalstylecss) — Internal Stylesheet
- [`GET /internal/docs`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internaldocs) — Swagger UI
- [`GET /internal/redoc`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internalredoc) — ReDoc UI
- [`GET /internal/openapi.json`](https://github.com/klswar0/Volvo-API-playground/wiki/Internal-endpoints#get-internalopenapijson) — OpenAPI Document