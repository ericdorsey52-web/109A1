# Pokédex App

## Project Description

Pokédex is an iOS application built using SwiftUI that retrieves Pokémon information from the PokéAPI. The application displays a list of the first 151 Pokémon and allows users to select a Pokémon to view additional information.

The detail screen displays the Pokémon's name, Pokédex number, sprite image, type, height, and weight. The application uses the MVVM architecture to organize the code and separate the user interface, data, and networking responsibilities.

## APIs Used

This project uses the [PokéAPI](https://pokeapi.co/), a free public API that provides Pokémon information.

## API Endpoints

**1. Pokémon List Endpoint**

`https://pokeapi.co/api/v2/pokemon?limit=151`

This endpoint retrieves the first 151 Pokémon, including their names and resource URLs.

**2. Pokémon Detail Endpoint**

`https://pokeapi.co/api/v2/pokemon/{id}`

This endpoint retrieves detailed information about an individual Pokémon using its Pokédex ID.

For example:

`https://pokeapi.co/api/v2/pokemon/25`

This retrieves information about Pikachu.

## URL Construction

The application uses `URLComponents` to construct API request URLs dynamically instead of hardcoding complete URLs.

For the Pokémon list, `URLQueryItem` is used to pass the limit parameter:

`URLQueryItem(name: "limit", value: "151")`

For the detail screen, the selected Pokémon's ID is added dynamically to the URL path. This allows the application to retrieve information about different Pokémon without creating separate hardcoded URLs.

The application uses `URLSession` and Swift's async/await functionality to perform network requests.

## Codable Modeling Choices

The application uses Swift `Codable` structs to decode JSON responses from the PokéAPI. The `Pokemon` model represents individual Pokémon in the list, while `PokemonResponse` represents the overall list response. A separate `PokemonDetail` model represents the detailed information returned by the API. Additional nested models, including `PokemonSprites`, `PokemonTypeSlot`, and `PokemonType`, are used to decode the sprite image and Pokémon types. Only the properties needed by the application are included in these models, which keeps the code organized and avoids decoding unnecessary API information.

## MVVM Architecture

The project follows the Model-View-ViewModel (MVVM) architecture with a separate Services layer.

- **Models:** Define the structure of Pokémon data received from the API.
- **Views:** Display the Pokémon list and individual Pokémon details.
- **ViewModels:** Manage application state, loading indicators, error messages, and communication with the service.
- **Services:** Handle API requests, URL construction, and JSON decoding.

## Loading and Error Handling

The application displays a loading indicator while Pokémon information is being retrieved. If a network request fails, an error message is displayed with a retry button so the user can attempt the request again.

## Known Limitations

- The application currently retrieves only the first 151 Pokémon.
- An internet connection is required to retrieve Pokémon information and images.
- The application does not currently store Pokémon data for offline use.
- The detail screen displays basic Pokémon information rather than every available statistic.

## Future Improvements to Error Handling

In the future, error handling could be improved by creating custom error types to identify different problems, such as an unavailable internet connection, an invalid URL, a server error, or a JSON decoding failure. The application could also implement automatic retry attempts, more descriptive error messages, and offline data caching to improve the user experience.

## Technologies Used

- Swift
- SwiftUI
- Xcode
- URLSession
- URLComponents
- URLQueryItem
- Codable
- Async/Await
- MVVM Architecture
