# BlazorPersistDemo

A minimal demo of the `[PersistentState]` attribute introduced in .NET 10 Blazor.

It compares two pages that fetch the same `WeatherForecast` API: one with `[PersistentState]`, one without. With the attribute, the server-prerendered state is serialized into the response HTML and restored on the WebAssembly client — so the browser makes **zero** calls to `/api/weather`. Without it, the client re-fetches on hydration — **one** call, with different random data than what was prerendered.

## Prerequisites

- .NET 10 SDK (`10.0.300` or later)

## Run

```sh
dotnet run --project BlazorPersistDemo
```

Then open:

| URL | `[PersistentState]` | Expected `/api/weather` calls in DevTools → Network |
| --- | --- | --- |
| `http://localhost:5297/test` | yes | **0** |
| `http://localhost:5297/test-no-persist` | no | **1** (and the visible data differs from the initial prerender) |

## What's in here

- `BlazorPersistDemo/Program.cs` — registers the `/api/weather` minimal API endpoint and a server-side `HttpClient` (used during prerender, loops back to the same host).
- `BlazorPersistDemo.Client/Program.cs` — registers the client-side `HttpClient`.
- `BlazorPersistDemo.Client/Pages/Test.razor` — page with `[PersistentState]`.
- `BlazorPersistDemo.Client/Pages/TestNoPersist.razor` — page without.
- `BlazorPersistDemo.Client/WeatherForecast.cs` — shared DTO.

The rest of the files come from `dotnet new blazor --interactivity WebAssembly`.

## License

MIT — see [LICENSE](./LICENSE).
