# Apron Dispatch documentation

Apron Dispatch is the desktop dispatch office of your own virtual airline. You plan a mission, the app checks it against runways, weather, weight and balance, fuel and maintenance, and you sign a dispatch release that prints like a real one. After the flight you record what actually happened; that feeds the pilot logbook and the airframe hours.

> **For flight simulation only.** Not certified, not for real-world operations.

![Operations board](images/01-operations-board.png)

## User guide

1. [Getting started](Getting-Started): install, first launch, settings, the main window.
2. [Airline and crew](Airline-and-Crew): naming your airline, the crew list.
3. [Missions and lifecycle](Missions-and-Lifecycle): planning a mission, Little Navmap plans, statuses and the dispatch release.
4. [Weather](Weather): METAR and TAF, flight categories, what the weather changes.
5. [Live flight and weather map](Live-Flight-Map): following the flight in X-Plane, radar and forecast.
6. [Runways](Runways): the runway database, choosing the runway, wind components and limits.
7. [Weight and balance](Weight-and-Balance): aircraft weights, load stations, CG envelope, the four weight checks.
8. [Fuel and performance](Fuel-and-Performance): the fuel plan and the takeoff calculation.
9. [Aircraft files](Aircraft-Files): performance tables for your aircraft, and how to make them.
10. [Post-flight and logbook](Post-Flight-and-Logbook): recording actuals and the pilot logbook.
11. [Maintenance](Maintenance): airframe hours and cycles, inspection intervals and alerts.
12. [Data and backups](Data-and-Backups): where your data lives, backups, restore and recovery.
13. [Alerts reference](Alerts-Reference): every alert the dispatch checks can raise.

## Developer guide

- [Building](Building): toolchain, build scripts, tests, packaging, CI and releases.
- [Architecture](Architecture): layers, main classes and the rules the code follows.
- [Ideas](Ideas): everything we might do one day. Add yours.

## Screens at a glance

| Tab | Purpose |
|---|---|
| Operations Board | All missions as a list or as a week of the fleet, counters (alerts, maintenance due) and a summary of the selected mission. |
| Missions | All missions with filters. Open, edit, duplicate or delete one with the buttons or a right-click. |
| Mission Briefing | The dispatch sheet, weather fetch, status changes, post-flight entry, print and PDF. |
| Live Flight & WX Map | The flight in X-Plane on a map, with radar, forecast and METARs along the route. |
| Airports Directory | Your airports and their runways; online lookup and runway download. |
| Fleet Registry | Aircraft, performance profiles, weight and balance, limits, maintenance programme. |
| Pilot Logbook | Completed flights per pilot with totals; CSV export. |
| Maintenance | Airframe totals and the state of every inspection. |
