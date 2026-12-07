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
- Accepts: location (latitude and longitude), type of weather data, and weather data elements
- Returns:

### My backend (Flask API)
GET /api/window-advice?period=day
- Does: returns the window advice value, filtered for period = day (or night)
- Accepts: period as a query parameter
- Returns: the values for that record (period, status, reason, open_from, close_by), sent back as JSON

GET /api/rules
- Does: returns the list of stored rules that are applied to the calculated values
- Accepts: nothing
- Returns:  

POST /api/rules
- Does: adds a new rule record
- Accepts:
- Returns:

PUT /api/rules/<id>
- Does: updates an existing rule record
- Accepts:
- Returns:

DELETE /api/rules/<id>
- Does: deletes a rule record
- Accepts:
- Returns:

REST principle: standard HTTP methods,

## Data Flow Diagram (Textual)

## Form Handling

## Technology Stack

## Implementation Steps

## Repository
https://github.com/cassiev2/restful-api-planning