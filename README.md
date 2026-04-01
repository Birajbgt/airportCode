# ✈️ airportcode

A simple Node.js module to find **airport IATA codes, ICAO codes, and country information**.  
You can search airports by country name, IATA code, or partial matches.

---

## 🚀 Installation

```bash
npm install airportcode
const airport = require("airportcode");

// Get IATA code from country name
const myCountry = "French Polynesia";
const code = airport.getCode(myCountry);
console.log(code); // Example: "AAA"

// Get country from IATA code
const country = airport.getCountry("AAA");
console.log(country); // "French Polynesia"

// Search airports by country name (partial match)
const searchCountry = "poly";
const countries = airport.searchCountry(searchCountry);
console.log(countries);
/*
[
  {
    iata: "AAA",
    icao: "NTGA",
    name: "Anaa Airport",
    location: "Anaa, Tuamotus, French Polynesia"
  }
]
*/

// Search airports by IATA code (partial match)
const searchCode = "AA";
const codes = airport.searchCode(searchCode);
console.log(codes);
/*
[
  {
    iata: "AAA",
    icao: "NTGA",
    name: "Anaa Airport",
    location: "Anaa, Tuamotus, French Polynesia"
  }
]
*/
# airportCode
