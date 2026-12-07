# RESTful API Plan

## API Selection
### PURPOSE
This app, using [Open-Meteo](https://open-meteo.com) API as the weather data source, is used to evaluate the weather during the day and night, providing guidance on if and when the windows should be opened based on a rule determination. The plan focuses on the web interface, with the API as a contract, and the n8n workflow as a second consumer.  

### COMPONENTS
- a Flask API which has stored rules and makes the guidance determinations
- a client side web interface, includes a form for the user to add and edit rules, and displays weather information and rule determination results - 15 minute refresh
- n8n workflow to trigger IoT Alexa notifications through the Voice Monkey service  - 2 runs per day

### WHY IT FITS
- Authentication: None required
- Rate limits: 10,000 API calls per day, 5,000 per hour and 600 per minute, free for non-commercial use
- CORS: enabled, allowing my client side web interface to read results from the API directly (https://github.com/public-apis/public-apis)
- Data volume: contains data needed for app - all weather fields for the design, projections for each hour for the next 24 hours, and the rate is more than adequate for expected 194 data calls per day (4 x hour, x 2 (direct API call & backend rules determination call) + 2 n8n pulls), more for manual refreshes, still under 10,000 limit. API offers up to 16 days of forecast, app only uses next 24 hours. https://open-meteo.com/en/docs#data_sources  https://open-meteo.com/en/terms

### REST PRINCIPLES

REST principle: stateless, every request carries all required parameters such as location (latitude and longitude), type of weather data (current or forecast), and weather data elements
REST principle: resource identification
Resource = forecast
Resource identifier = latitude=33.90948&longitude=-81.13754

Base URL: https://api.open-meteo.com
Endpoint URL: https://api.open-meteo.com/v1/forecast
Full example: GET https://api.open-meteo.com/v1/forecast?latitude=33.90948&longitude=-81.13754&hourly=temperature_2m,precipitation_probability,wind_speed_10m&temperature_unit=fahrenheit&wind_speed_unit=mph&timezone=America/New_York&forecast_days=2


## Endpoint Mapping

### Open-Meteo (public API)
GET https://api.open-meteo.com/v1/forecast
- Does: returns the weather forecast for a location
- Required: location (latitude and longitude)
- Accepts: location type of weather data, and weather data elements
- Returns: {"error":true,"reason":"Provide latitude and longitude, or a bounding_box."}

### My backend (Flask API)
GET /api/window-advice?period=day
- Does: returns the window advice value, filtered for period = day (or night)
- Accepts: period as a query parameter
- Returns: the values for that record (period, status, reason, open_from, close_by), sent back as JSON

GET /api/rules
- Does: returns the list of stored rules that are applied to the calculated values
- Accepts: nothing
- Returns: list of rules as JSON

POST /api/rules
- Does: adds a new rule record
- Accepts: JSON format, rule parameters 
- Returns: the new rule

PUT /api/rules/<id>
- Does: updates an existing rule record
- Accepts: the rule ID, plus JSON for the field(s) being changed
- Returns: the updated rule

DELETE /api/rules/<id>
- Does: deletes a rule record
- Accepts: the rule ID
- Returns: rule deletion message

REST principle: standard HTTP methods
GET - select
POST - insert
PUT - update
DELETE - delete

## Data Flow Diagram (Textual)

## Data Flow Diagram (Textual)

When the page opens, it starts two fetches at the same time. Each one fills its own part of the page, so if one fails, the other still shows.

### Lane 1: Forecast (page to Open-Meteo)
1. The page sends an asynchronous GET to Open-Meteo for current and hourly weather in one request. While it waits, a loading message shows.
2. Fetch settings: mode cors (Open-Meteo allows cross-origin requests), no credentials sent, since no key is needed.
3. Success: the response is held in browser memory in a JavaScript variable. The page pairs up the hourly lists by position (time, temperature, rain chance, wind) into rows, then shows the current weather at the top and the hourly table below it.
4. Failure (network error or no answer): retry twice, then show "Forecast unavailable" in that spot.
5. Empty response: show "No forecast data" instead of an empty table.

### Lane 2: Window advice (page to my backend)
1. The page asks the backend for the advice (GET /api/window-advice). While it waits, a loading message shows.
2. Inside the backend: it fetches its own forecast from Open-Meteo, reads the rules from SQLite, checks the forecast against the rules, and builds the day and night advice. The page does no calculating.
3. Success: the page shows each period's status and reason.
4. Conditional styling: each period is styled by its status (open, closed or unavailable), so the answer can be read at a glance.
5. Failure: retry twice, then show "Advice unavailable" in that spot.

### Refresh
Every 15 minutes, both lanes run again, matching Open-Meteo's 15-minute update interval.

### Design note
The page calls Open-Meteo directly because this assignment asks for a client-side fetch from a public API. That means Open-Meteo is called twice: once by the page and once by the backend. A production build would route everything through the backend for a single source of truth.

Fetch settings: mode set to CORS, no credentials sent.
Conditional styling: the advice is colored by status: open, closed, or unavailable.
Retries: if a fetch fails, try again twice, then show unavailable.
Refresh: the page re-fetches every 15 minutes.

## Form Handling

### Form fields and validation
- Season: dropdown (heating, cooling, any), required. The backend works out the current season from the temperatures and applies only the rules that match.
- Weather field: dropdown (temperature, rain chance, wind speed), required. These are the Open-Meteo fields the rules check. Wind gusts could be added later.
- Comparison: dropdown (above, below), required.
- Threshold: number, required, within a range by field:
  - temperature: 50 to 90 °F
  - rain chance: 0 to 100 %
  - wind speed: 0 to 50 mph
- Message: text, required. This is what Alexa announces when the rule fires.

### JSON payload
Each form control fills one key. Before sending, the page turns the object into JSON text.
    {
      "season": "cooling",
      "field": "temperature",
      "comparison": "above",
      "threshold": 74,
      "message": "Close the windows, it's warming up out there"
    }

### Contract with the backend
- Endpoint and method: POST /api/rules to add a rule, PUT /api/rules/<id> to edit one
- Expected fields: season, field, comparison, threshold, message
- Content type: application/json
- Authentication: no token, because the backend runs only on the home network. If it were ever opened to the internet, a token would be added.

## Technology Stack

## Technology Stack

### Back end
- Python and Flask: one app that serves the web page and hosts the API, which stores the rules, calculates the window advice, and serves both the page and the n8n workflow.
- SQLite: stores the rules. Simple and lightweight, needs no separate database server, and only has to handle a small number of records at very low volume.

### Front end
- HTML: the structure of the page, meaning the current weather, the hourly table, the advice panel and the rules form.
- CSS: the look, including the status styling (open, closed, unavailable).
- JavaScript (fetch): the action, meaning the asynchronous GET to Open-Meteo, the calls to the backend API, filling the table, and checking the form before it's sent.

### Testing
- pytest (used in Module 6, Exercise 1): tests the Python backend.
  - Fetch logic: for a known forecast, the advice comes back correct.
  - Error handling: when Open-Meteo doesn't answer, the advice comes back "unavailable."
  - Form validation: a threshold outside its range (for example, 200 °F) is rejected.
- Browser DevTools, Network tab: tests the page side by watching each fetch and checking what came back.

## Implementation Steps

1. Project setup (2 hours)
   - Create the repo, the Flask app and the SQLite database file with the rules table.
   - Depends on: nothing; this is the starting point. Builds on the SQLite setup from M4 A2.
   - Done when: the Flask app runs locally and the rules table exists.

2. Fetch GET with loading and error states (2 hours)
   - Asynchronous fetch to Open-Meteo (current and hourly) and to /api/window-advice; loading message, retry twice, unavailable message.
   - Depends on: step 1.
   - Done when: both fetches return data, and turning off the network shows "unavailable."

3. Render the current weather and the hourly table (1.5 hours)
   - Pair the hourly lists into rows and display them, with the current weather on top.
   - Depends on: step 2.
   - Done when: the table shows today's hours, and an empty response shows "No forecast data."

4. Form controls and validation, plus the rules endpoints (3 hours)
   - The add and edit rule form with the five fields and validation rules; POST, PUT and DELETE /api/rules.
   - Depends on: step 1 (database).
   - Done when: a valid rule saves, and an out-of-range threshold is rejected.

5. Conditional styling (1 hour)
   - Style each period's advice by status: open, closed or unavailable.
   - Depends on: steps 2 and 3.
   - Done when: each status looks different at a glance.

6. Final review, testing and documentation (2 hours)
   - pytest tests for fetch logic, error handling and validation; README.
   - Depends on: all steps above.
   - Done when: tests pass and the README explains how to run the app.

Total: about 11.5 hours.

## Repository
https://github.com/cassiev2/restful-api-planning
