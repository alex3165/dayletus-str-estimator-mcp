# Dayletus MCP Server

The Dayletus MCP server provides holiday rental income estimation powered by real Airbnb market data for properties in the United Kingdom and France. Use it to analyze potential rental revenue, average daily rates, and occupancy rates based on property characteristics and location.

## MCP Server URL

```
https://www.dayletus.com/api/mcp/server
```

## Connecting to Claude

Add the following configuration to your Claude Code `mcpServers` block:

```json
{
  "mcpServers": {
    "dayletus": {
      "type": "url",
      "url": "https://www.dayletus.com/api/mcp/server"
    }
  }
}
```

## Available Tools

### `get_rental_calculator_options`

Retrieve valid regions and property types for a specific country before calling the income estimator.

**Parameters:**

- `countryCode` (required): Country code — either `GB` (United Kingdom) or `FR` (France)
- `sourceMarket` (required): The market from which guests typically originate (e.g., `GB`, `FR`, `US`)

**Purpose:**
Returns a list of valid regions and property types available for the specified country, which can then be used as inputs for `estimate_rental_income`.

**Example:**

```json
{
  "countryCode": "GB",
  "sourceMarket": "GB"
}
```

---

### `estimate_rental_income`

Estimate annual rental income, average daily rate, and occupancy rate for a holiday rental property.

**Parameters:**

- `accommodates` (required): Number of guests the property can accommodate (1–10)
- `bedrooms` (required): Number of bedrooms (0–10)
- `countryCode` (required): Country code — `GB` or `FR`
- `propertyType` (required): Type of property. One of:
  - `boat`
  - `cabin_tent`
  - `apartment`
  - `house`
  - `private_room`
  - `hotel_room`
  - `shared_room`
- `sourceMarket` (required): Guest origin market (e.g., `GB`, `FR`, `US`)
- `region` (optional): Specific region or city within the country (e.g., `London`, `Edinburgh`, `Greater Manchester`, `Bristol` for GB; various cities and regions for FR). Use `get_rental_calculator_options` to retrieve valid regions.

**Purpose:**
Returns estimated:

- **Annual revenue** in local currency
- **Average daily rate (ADR)** in local currency
- **Occupancy rate** as a percentage

**Example:**

```json
{
  "accommodates": 4,
  "bedrooms": 2,
  "countryCode": "GB",
  "propertyType": "apartment",
  "sourceMarket": "GB",
  "region": "London"
}
```

## Example Prompts

Here are some natural language prompts you can use with Claude when the Dayletus MCP server is connected:

1. **"How much could I earn from renting a 2-bedroom apartment in London that sleeps 4 people?"**

2. **"What's the estimated rental income for a 3-bedroom house in Edinburgh for UK guests?"**

3. **"Show me the average daily rate and occupancy for a private room in Bristol that accommodates 2 guests."**

4. **"What regions are available for rental income estimates in France?"**

5. **"Estimate the annual revenue for a 4-bedroom house in Greater Manchester that can host 8 people."**

## Supported Locations

### United Kingdom (GB)

- **London** (with borough-level regions including Central London, Westminster, Camden, Hackney, Tower Hamlets, and more)
- **Edinburgh**
- **Bristol**
- **Greater Manchester**
- Additional regions across England, Scotland, Wales, and Northern Ireland

### France (FR)

- Multiple cities and regions across France

Use the `get_rental_calculator_options` tool to retrieve the complete, up-to-date list of supported regions for each country.

## Learn More

Visit [Dayletus](https://www.dayletus.com) to explore our holiday rental booking platform and rental income calculator.

---

**License:** MIT
**Copyright:** Dayletus
