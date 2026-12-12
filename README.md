# Weather

A weather app in plain HTML, CSS and JavaScript. Type a city, see what it is doing right now, the next 24 hours and the next 7 days.

No framework, no build step, no `npm install`, no API key. One file.

![Weather, showing Hyderabad](screenshots/01-desktop.png)

Live data comes from [Open-Meteo](https://open-meteo.com), which is free for non-commercial use and does not ask for a key.

---

## Run it

1. Download the folder.
2. Double-click `index.html`.

That is it. It opens in your browser and starts loading Hyderabad.

If you want a proper dev setup, open the folder in VS Code and use the **Live Server** extension, or run `python -m http.server` in the folder and visit `http://localhost:8000`. Either works, because the API sends the CORS header that lets a page on any origin call it.

---

## What is in the box

```
weather/
  index.html      the app: markup, styles and JavaScript in one file
  README.md       this file
  screenshots/    what it looks like
```

One file is deliberate. It is a student project, it has no dependencies, and everything you would be asked about is in one place, top to bottom, in this order:

1. settings and element lookups
2. the two API addresses
3. weather codes turned into words and icons
4. small helpers
5. searching for a city
6. loading the weather
7. drawing it on the page
8. the °C / °F switch
9. recent cities in `localStorage`
10. start up

The comments inside the file explain each block. This README explains the ideas behind them.

---

## Where the data comes from

Two endpoints, both free, both without a key.

**1. Geocoding.** A city name is not a coordinate, and the weather API only understands coordinates. So the name is sent to a search endpoint first.

```
https://geocoding-api.open-meteo.com/v1/search?name=Hyderabad&count=6&language=en&format=json
```

It answers with a list of matches:

```json
{
  "results": [
    {
      "name": "Hyderabad",
      "latitude": 17.38405,
      "longitude": 78.45636,
      "country": "India",
      "country_code": "IN",
      "admin1": "Telangana",
      "timezone": "Asia/Kolkata"
    }
  ]
}
```

Note `count=6`: the app asks for six matches so the dropdown can show "Hyderabad, Telangana, India" and "Hyderabad, Sindh, Pakistan" as two different places instead of guessing.

If nothing matches, the `results` key is missing entirely. That is why the code writes `data.results || []` instead of assuming it is there.

**2. Forecast.** Coordinates go in, weather comes out.

```
https://api.open-meteo.com/v1/forecast?latitude=17.38405&longitude=78.45636
  &current=temperature_2m,relative_humidity_2m,apparent_temperature,weather_code,wind_speed_10m
  &hourly=temperature_2m,weather_code
  &daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max
  &timezone=auto&forecast_days=7
```

The response is a single object with three parts:

```json
{
  "current": { "time": "2026-12-12T09:00", "temperature_2m": 24.2, "weather_code": 0, "relative_humidity_2m": 54 },
  "hourly":  { "time": ["2026-12-12T00:00", "..."], "temperature_2m": [21.1, "..."] },
  "daily":   { "time": ["2026-12-12", "..."], "temperature_2m_max": [31.3, "..."], "temperature_2m_min": [19.5, "..."] }
}
```

The hourly and daily parts are **arrays that line up by index**. `hourly.temperature_2m[5]` is the temperature at `hourly.time[5]`. Nothing labels the pairs, so if you filter one array you must filter the other by the same index. That is the single easiest thing to get wrong in this project.

### Why no API key

Most weather APIs (OpenWeatherMap, WeatherAPI and friends) give you a key, and a key in front-end code is public the moment you push to GitHub. Anyone can read it in the browser's network tab, and most of those keys cost money once someone else uses them.

Open-Meteo needs no key, so there is nothing to hide and nothing to leak. That is the whole reason it was picked. If you later switch to a keyed API, the call has to move to a backend, which is exactly what the "simple backend" project is for.

---

## What happens when you search, step by step

1. You type. After 300 ms without another keystroke, the geocoding endpoint is asked for matches.
2. The dropdown shows up to six places, each with a flag and a region, so two cities with the same name are distinguishable.
3. You click one (or press Enter). The input is cleared and the dropdown closes.
4. `loadWeather(place)` starts a request to the forecast endpoint with that place's latitude and longitude.
5. While it waits, the skeleton cards show.
6. The JSON arrives, gets stored in `state.data`, and `render()` draws the current card, the chart and the week.
7. The place is saved to `localStorage`, so the next visit opens on it.

If step 2 fails, the error card says so and offers Try again. If step 4 fails, the same thing happens with a different message. The page never goes blank and never shows a spinner forever.

---

## The part to be able to explain: fetch and async

If you can explain this section without notes, you can carry the interview.

### A Promise is a placeholder for a value that is not ready yet

`fetch` does not return the data. It returns a **Promise**, which is an object that says "I will have a result later, or I will fail". You do not know which yet, so you cannot read the value immediately.

There are two ways to wait for it.

**Old style, `.then`:**

```js
fetch(url)
  .then(function (response) { return response.json(); })
  .then(function (data) { console.log(data); })
  .catch(function (error) { console.error(error); });
```

**Modern style, `async` / `await`, which this project uses:**

```js
async function getWeather(url) {
  const response = await fetch(url);   // pause here until the response arrives
  const data = await response.json();  // pause again while the body is parsed
  return data;
}
```

`await` only works inside a function marked `async`, and an `async` function always returns a Promise itself. That is why `loadWeather` can be awaited by whoever calls it, even though it has no `return` value.

The two styles do the same thing. `await` just reads top to bottom instead of nesting, which is why it is easier to debug.

### Three things people get wrong with `fetch`

**1. `fetch` does not reject on a 404 or a 500.**

It only rejects when the request could not be made at all: no internet, wrong domain, blocked by CORS. A server answering "404 Not Found" is still a successful HTTP conversation, so the Promise resolves. You have to check yourself:

```js
if (!response.ok) {
  throw new Error('Request failed with status ' + response.status);
}
```

`response.ok` is `true` for status codes 200 to 299. The `throw` inside an `async` function turns into a rejected Promise, which the nearest `catch` picks up.

**2. `response.json()` is asynchronous too.**

The headers arrive before the body. `response.json()` reads the rest of the body and parses it, and it returns a Promise. Forgetting the second `await` gives you a Promise where you expected an object, and then `.current.temperature_2m` is `undefined`.

**3. JSON is text, not JavaScript.**

`JSON.parse` turns text into objects, arrays, strings, numbers, booleans and `null`. It cannot carry functions, `undefined` or dates. So `current.time` is the string `"2026-12-12T09:00"`, not a `Date` object, and the code slices it as text rather than parsing it.

### Error handling, in the order it happens

```js
try {
  const response = await fetch(url, { signal: controller.signal });
  if (!response.ok) throw new Error('status ' + response.status);
  const data = await response.json();
  render(data);
} catch (error) {
  if (error.name === 'AbortError') return;  // we cancelled it, not a real failure
  showError('Could not load the weather', friendlyMessage(error));
}
```

Four separate failure points, one `catch`:

- the request never leaves (offline) → `TypeError: Failed to fetch`
- the server answers with an error status → our own `throw`
- the body is not valid JSON → `SyntaxError` from `.json()`
- we cancelled it on purpose → `AbortError`

`friendlyMessage()` exists because "Failed to fetch" means nothing to a user. It turns that one into "The weather service could not be reached. Check your internet connection and try again."

### Why there is an `AbortController`

Search "London", then quickly search "Tokyo". Two requests are now running. The London one was asked first but might answer last, and it would then overwrite Tokyo's weather on a page whose title says Tokyo.

`AbortController` cancels the request that is no longer wanted:

```js
if (state.controller) state.controller.abort();   // cancel the old one
state.controller = new AbortController();          // start a fresh one
const data = await fetchForecast(place, state.controller.signal);
```

The cancelled `fetch` rejects with `AbortError`, which the catch block ignores. `state.requestId` is a second guard for the case where the old request had already finished before the abort.

This is a real bug that shows up on slow connections, not a theoretical one. It is also a good answer to "tell me about a bug you fixed".

### Why the typing is debounced

Without a delay, typing "Hyderabad" fires nine requests, one per letter. They come back in whatever order the network decides, so the dropdown can end up showing results for "Hyder" after results for "Hyderaba".

```js
clearTimeout(debounceTimer);
debounceTimer = setTimeout(function () { loadSuggestions(text); }, 300);
```

Every keystroke cancels the previous timer and starts a new one. Only a 300 ms pause lets a request through. Nine requests become one.

### The minimum you should be able to write from memory

```js
async function getJSON(url) {
  const response = await fetch(url);
  if (!response.ok) throw new Error('Status ' + response.status);
  return response.json();
}

getJSON('https://api.open-meteo.com/v1/forecast?latitude=17.38&longitude=78.45&current=temperature_2m')
  .then(function (data) { console.log(data.current.temperature_2m); })
  .catch(function (error) { console.error(error.message); });
```

If you can write that, explain the two `await`s, and say what `response.ok` is for, you are ahead of most final-year candidates on this topic.

---

## Weather codes

Open-Meteo does not send the word "rain". It sends a number from the WMO code table: `0` clear, `2` partly cloudy, `61` light rain, `95` thunderstorm, and so on.

The `WEATHER_CODES` object in the file maps each number to two things: text for the user, and the name of an icon to draw. The `describe()` function looks a code up, and falls back to "Unknown" if the code is not in the table. A new code from the API can therefore never crash the page.

If you want a real weather icon set later, this is the one function to change.

---

## The chart

The 24 hour chart is an SVG built as a string. No chart library.

The maths is two lines:

```js
x = leftPadding + index * (width - padding) / (count - 1)   // spread points across the width
y = topPadding + (warmest - value) * (height - padding) / (warmest - coldest)
```

`x` maps a position in the array to a horizontal pixel. `y` is inverted because SVG counts down from the top, so the warmest temperature sits highest.

Everything else is presentation: a path through the points, a filled area under it, a dot and a label every three hours. All 24 labels would overlap, which is why it is every third one, and every sixth on a narrow screen. The chart is drawn to the width of its container, so a phone gets a smaller chart with fewer labels instead of a sideways scrollbar.

The week bars use the same idea. All seven rows share one scale from the coldest night to the warmest day, so a long bar really does mean a hotter day.

---

## localStorage

Three small things survive a reload: the unit, the last city, and up to five recent cities. `localStorage` stores strings only, so each value is saved with `JSON.stringify` and read back with `JSON.parse`.

Every read and write is wrapped in `try`/`catch`. Storage can be blocked (private browsing, some browser settings), and a project that throws on startup because storage is off is a bad project. Here, if storage fails, the app forgets but keeps working.

---

## Make it yours before you push

- Change the name. Baadal is a placeholder, not a brand.
- Change the two colours at the top of the `<style>` block: `--accent` and `--warm`.
- Change `DEFAULT_PLACE` to your own city.
- Add a "feels like" note, or a humidity chart, or an hourly rain strip, and say so in the README.
- Read the file once and rewrite one function yourself, in your own words, even if it ends up similar. You will be asked "did you write this?", and the honest answer is "this started as a starter I read line by line, and here is what I changed and why". A repo you can explain beats a fancier one you cannot.

---

## Questions you will be asked about this project

**Why not use a framework?**
There is no state that needs coordinating and no routing. React would add a build step and 40 KB to save about 20 lines here. The point of this project was to understand `fetch`, and a framework hides it.

**What happens if the API is down?**
`fetch` rejects or `response.ok` is false, the catch block runs, the skeleton is hidden and the error card shows with a Try again button that re-runs the last request.

**What is CORS and why does this work without a backend?**
A browser blocks a page from reading a response from another origin unless that server allows it with an `Access-Control-Allow-Origin` header. Open-Meteo sends `*`, so any page may call it, including one opened from a file. A keyed API that does not send that header cannot be called from the browser at all.

**Why store the weather in `state` instead of reading the DOM?**
Because switching °C to °F needs the original numbers. If the only copy of the temperature were the text on the page, converting back and forth would round twice and drift. The DOM is the output, `state` is the truth.

**How would you add a refresh every 10 minutes?**
`setInterval(loadWeather, 600000)` with the current place, plus `visibilitychange` to refresh when the tab comes back. It would need care: a refresh while the user is reading should not flash the skeleton, so `loadWeather` would take a `quiet` flag that skips `showLoading()`.

**What would you change for production?**
Cache responses for 10 minutes in `localStorage` and show the cached data immediately with a "last updated" time, add a service worker for offline, and move to a keyed API behind a backend if the free tier ever stops fitting.

---

## Limits

- Free for non-commercial use. Read Open-Meteo's terms before putting ads on it.
- No geolocation. It was left out on purpose: browsers block it on `file://` pages, and a button that fails on a double-click is worse than no button.
- Times are the city's local times, from `timezone=auto`. They are not converted to the reader's timezone, which is correct for weather and confusing if you expect otherwise.
- The chart is 24 hourly points, not a smooth curve. Interpolating between them would look nicer and would be inventing data.
- Units are °C and °F for temperature. Wind stays in km/h.
